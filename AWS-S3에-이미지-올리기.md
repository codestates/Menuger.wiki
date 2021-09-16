# AWS S3 버킷 생성 & 정책 설정

1. Amazon S3 버킷 만들기

![image](https://user-images.githubusercontent.com/38288479/133671884-21d350bc-0fb1-4b67-b794-b1e56650f4f8.png)  

(recipe-image가 이미 존재하는 버킷 이름이여서 recipe-upload-image로 대체)

2. S3에 저장한 이미지에 대하여 접근을 허용해야 하므로 액세스 차단 설정을 해제

![image](https://user-images.githubusercontent.com/38288479/133672048-71f689e4-fff3-48b8-8025-ebcd82f86aac.png)  

3. 테스트를 위해 이미지 파일을 한 개 업로드한다.

![image](https://user-images.githubusercontent.com/38288479/133672097-a01a04dd-e9d3-46a2-b35c-e733478a6c4e.png)  
4. 해당 이미지 url에 대하여 접근을 시도하면 `access denied`

![image](https://user-images.githubusercontent.com/38288479/133672352-70bb7d0f-4d74-48e6-895f-de68ad5d0a2b.png)  

5. `S3 버킷 정책 만들기`

그 전에 다시 짚고 넘어가야 하는 부분

![image](https://user-images.githubusercontent.com/38288479/133672414-580aebc2-3fdc-4162-9916-be617e377118.png)  

- Client(React.js)에서 새 이미지를 저장하거나, 삭제하는 등의 행위는 반드시 Server(Node.js)를 통해서 AWS S3에 접근하여 이루어진다. 하지만 이미지 조회는, Client 에서 AWS S3에 저장된 이미지 url 정보를 통해 바로 이루어진다.(물론 Server를 통해 DB에 저장된 이미지 파일이름을 취득했다는 전제)
- CDN ⇒ performance 를 위한 설정
- 버킷 정책 설정을 통해 얻고자 하는 것은 AWS S3에 저장된 사진들을 외부(public)에서 자유롭게 읽을 수 있게 허용해주는 것.( `#2` 에서 액세스 차단 설정 해제를 해준 것 만으로는 부족하다)

권한 탭 > 버킷 정책 > 편집 > 정책 생성기 Click

- 정책 타입을 S3 Bucket Policy로 설정한다

![image](https://user-images.githubusercontent.com/38288479/133672475-404a9b7e-81b0-44af-951c-165168e866a4.png)  

- Add Statements

![image](https://user-images.githubusercontent.com/38288479/133672770-3fce8b81-ade2-46a0-8d30-bb0ea289b394.png)  

**Principal**: *  
**Actions**: GetObject  
**ARN**: arn:aws:s3:::recipe-upload-image/raw/*  

버킷 ARN은 바로 이전의 버킷 정책 페이지에서 복사할 수 있는 값이고, 
`/raw/*` 는 하위의 raw 폴더(아직 생성 전)의 모든 파일들을 외부로 노출할 것이라는 뜻

 이후 Add Statement > Generate Policy > 해당 policy를 복사한 후 버킷 정책에 붙여넣고 저장

6. 객체 탭 > 폴더 만들기 > raw 생성 > raw 폴더에 이미지 추가

![image](https://user-images.githubusercontent.com/38288479/133672534-adf242f6-aa0d-42a0-8c69-85aa1ad09599.png)  

정책 설정 완료! 🎉 이제 해당 이미지에 대한 url로 접근하면 이미지를 확인할 수 있다.

# Identity and Access Management(IAM)

**백엔드를 위한 정책 & 사용자 만들기 (`이미지 저장/삭제`)**

정책 탭 > 정책 생성

서비스: S3

허용되는 작업 지정: DeleteObject, PutObject

![image](https://user-images.githubusercontent.com/38288479/133672620-43470940-1c66-4b19-9dda-50e09c3679ab.png)  

리소스: 특정 리소스

arn 추가

![image](https://user-images.githubusercontent.com/38288479/133673583-e5c9a018-b520-4e25-ab4c-b023fc5b1393.png)  

아까와 달리 /raw 를 제외한 이유는 recipe-upload-image 버킷에서 raw 폴더 뿐만 아니라 resized 된 이미지 등 여러 object에 대한 접근을 허용하기 위해서이다.

다음으로 정책이름을 설정해주고 정책을 생성한다

![image](https://user-images.githubusercontent.com/38288479/133673142-0b0f2dce-a5dd-428a-b9e7-7ec016aebbf8.png)  

사용자 탭 > 사용자 추가

![image](https://user-images.githubusercontent.com/38288479/133673194-9c5d86b5-a231-4067-8b2c-cfce7cc4d8e0.png)  

![image](https://user-images.githubusercontent.com/38288479/133673258-cb5fae6b-1172-4472-ba1c-3e01ffb64d60.png)  

3, 4 단계에서는 추가적으로 설정할 사항이 없으므로 넘긴다.

![image](https://user-images.githubusercontent.com/38288479/133673314-0b64eaac-4ce1-4e05-9bd7-cc712000270d.png)  

`액세스 키 ID`와 `비밀 액세스 키`는 `.env` 파일에서 관리하도록 한다 (외부유출금지!)

## multer-s3를 사용해서 AWS S3 버킷에 이미지 저장하기

```bash
npm i aws-sdk multer-s3
```

이전에 IAM 설정을 통해 얻은 accessKey 와 secretKey를 이용하면 S3에 연결 할 수 있는 S3 service object를 생성할 수 있다. [참고 링크](https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/s3-example-creating-buckets.html)

`server/aws.js`

```jsx
const aws = require("aws-sdk");
const { AWS_ACCESS_KEY, AWS_SECRET_KEY } = process.env;

const s3 = new aws.S3({
  accessKeyId: AWS_ACCESS_KEY,
  secretAccessKey: AWS_SECRET_KEY,
});

module.exports = { s3 };
```

multerS3 패키지를 사용해서 storage 객체를 설정할 수 있다. 이 때 bucket 이름은 처음에 S3 버킷 생성 당시 설정했던 이름이다.

`server/middleware/imageUpload.js`

```jsx
const multer = require("multer");
const { v4: uuid } = require("uuid");
const mime = require("mime-types");
const multerS3 = require("multer-s3");
const { s3 } = require("../aws");

const storage = multerS3({
  s3,
  bucket: "recipe-upload-image",
  key: (req, file, cb) =>
    cb(null, `raw/${uuid()}.${mime.extension(file.mimetype)}`),
});

const fileFilter = (req, file, cb) => {
  if (["image/png", "image/jpeg"].includes(file.mimetype)) {
    cb(null, true);
  } else {
    cb(new Error("invalid file type."), false);
  }
};
const MB = 1024 * 1024;
const limits = { fileSize: 5 * MB };
const upload = multer({ storage, fileFilter, limits });

module.exports = { upload };
```

위의 설정을 적용 후 client에서 전달받은 파일 객체를 `upload` 하게되면 server에서 생성한 파일이름으로 S3 bucket의 raw 폴더로 이미지 파일을 저장하게 된다.

## presigned url 생성하기

[링크](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/S3.html#createPresignedPost-property)

![image](https://user-images.githubusercontent.com/38288479/133673391-d98dbf3e-02b7-40fc-bde5-dc073a8302ff.png)  

aws 객체가 제공하는 getSignedUrl 메서드를 통해 presignedUrl을 얻어낸 후 client에 제공해주면, client에서는 server의 도움 없이 aws S3 에 직접 이미지를 post 할 수 있게 된다. `client → server → S3`로 이미지 데이터를 전송하는 대신 `client → server → client` 과정을 거쳐 presignedUrl을 얻은 후에는, `client → aws S3`에 이미지 데이터를 저장할 수 있게 되는것이다. 상대적으로 파일 크기가 큰 이미지 데이터를 client에서 바로 aws s3에 저장하는 것은 성능상의 이점이 있다. presignedUrl이 외부에 노출되면 누구나 aws S3에 사진을 업로드할 수 있어서 위험하지 않을까? 라는 고민이 든다면 맞다. 그래서 presignedUrl은 유통기한이 있고(초단위 설정가능), 노출되지 않도록 해야한다.

`BE` 쪽의 코드는 아래와 같다.
중요한 점은 서버에서 presignedUrl과 함께 imageKey 라는 값을 client로 보내야한다. client는 전달받은 imageKey를 파일 이름으로  aws S3에 이미지를 저장한다. 이 imageKey는 server에서 mongoDB에 저장할 때 사용할 이미지 파일 이름이며 고유한 값이다. (S3와 mongoDB에서 이미지 파일 이름이 같아야 get 메서드를 통해 조회가 가능하므로!) 

아래의 코드를 요약하자면,

1. client에서 `파일 타입`만을 배열로 보내준다(여러 파일을 동시에 업로드 하기 위해)
2. server 에서는 `uuid() + 파일타입` 연산을 통해 새로 저장될 이미지 파일의 이름으로 사용한다.
3. 위의 (예비)이미지 파일명 `imageKey`와 aws s3에 접근할 수 있는 `presigned`(url) 를 client에 반환
(이 때 파일마다 서로 다른 presignedUrl이 반환된다. (1개의 presignedUrl로 1개의 이미지 파일 저장)

```jsx
imageRouter.post("/presigned", async (req, res) => {
  try {
    // TOOD: 로그인 되어있지 않다면 throw new Error('권한이 없습니다');
    const { contentTypes } = req.body;
    if (!Array.isArray(contentTypes)) throw new Error("invalid contentTypes");

    const presignedData = await Promise.all(
      contentTypes.map(async (contentType) => {
        const imageKey = `${uuid()}.${mime.extension(contentType)}`;
        const key = `raw/${imageKey}`;
        const presigned = await getSignedUrl({ key });
        return { imageKey, presigned };
      })
    );
    res.json(presignedData);
  } catch (err) {
    res.status(400).json({ message: err.message });
  }
});
```

아래는 client에서 aws S3에 이미지 파일을 저장 후 얻은 key 값과 파일명을 server 에 보내서 mongoDB에 저장하는 코드

```jsx
imageRouter.post("/", upload.array("image", MAX_CNT), async (req, res) => {
  try {
    const { images } = req.body;
    const imageDocs = await Promise.all(
      images.map((image) =>
        new Image({
          key: image.imageKey,
          originalFileName: image.originalname,
        }).save()
      )
    );

    res.status(201).json(imageDocs);
  } catch (err) {
    res.status(400).json({ message: err.message });
  }
});
```

### S3 권한 > CORS(Cross-origin 리소스 공유)

AllowedOrigins을 추가해주어야 CORS 오류를 해결할 수 있다.

```json
[
    {
        "AllowedHeaders": [
            "*"
        ],
        "AllowedMethods": [
            "POST"
        ],
        "AllowedOrigins": [
            "http://localhost:3000"
        ],
        "ExposeHeaders": []
    }
]
```