서버에서 회원가입 진행시에 사용자로부터 전달받은 이메일이 이미 DB에 존재하는지 검사하는 부분이 있다.
중복가입을 막기 위해서 당연히 필요한 부분이다. 만약 DB에 이미 저장된 email과 같은 email이 사용자로부터 전달되었다면
`status 400` 코드와 함께, `이미 존재하는 이메일입니다` 라는 메시지를 Client에 응답하고 있다. 아래는 Server 쪽 코드이다.
```js
try {
    const { email } = req.body;

    if (!email) {
      return res.status(400).send({ message: '이메일을 입력받지 않았습니다.' });
    }

    User.findOne({ email }, (err, user) => {
      if (err) {
        return res.status(400).send(err);
      }
      if (user) {
        return res.status(400).send({ message: '이미 존재하는 이메일입니다.' });
      } else {
        return res.status(200).send({ message: '사용가능한 이메일입니다.' });
      }
    });
  } catch (err) {
    return res.status(500).send({ message: err.message });
  }
```

클라이언트에서는 사용자가 email을 입력했을 때 자동적으로 서버에 전송하여 중복검사를 요청하게 되는데, 서버로부터 어떤 오류인지 응답을 받기 위하여
후속처리 메서드인 then을 사용한 후 status 가 200이 아닌 상황에 대하여 resolve 시키는 코드를 추가하였고, 오류에 대한 처리를 위해
후속처리 메서드 catch를 사용하여 서버로부터 오류 메시지를 받으려고 하였다. 예상과는 다르게 서버에서 응답한 message를 클라이언트에서 확인할 수 없었다.
또한 개발자도구에서 console 창을 확인할 경우 중복된 이메일 값을 입력한 경우 아래 사진과 같이 에러 메시지가 떠서 상당히 불쾌했다.  
![image](https://user-images.githubusercontent.com/38288479/135077708-aa33f18e-a401-4200-8780-6b6964150172.png)  
서버에서 400을 반환하지만, 상정하고 있던 에러이기 때문에 클라이언트에서 이를 처리하여 사용자에게 이메일이 중복인지 아닌지를 전달할 계획이었기 때문이다.
아래는 클라이언트에서 서버에 중복검사를 위해 요청보내는 코드 일부이다.
```js
const validateEmail = email => {
    return new Promise(resolve => {
      const isValid = validator('email', email);
      if (isValid) {
        axios
          .post(`${process.env.REACT_APP_ENDPOINT_URL}/users/email`, { email })
          .then(({ data: { message }, status }) => {
            if (status === 200) {
              resolve({ result: true, message });
            } else {
              resolve({ result: false, message });
            }
          })
          .catch(err => {
            resolve({ result: false, message: err.message });
          });
      } else {
        resolve({ result: false, message: '사용 불가능한 이메일 형식입니다.' });
      }
    });
  };
```

해결책은 https://github.com/axios/axios/issues/960 에서 쉽게 찾을 수 있었다. 에러로 넘어온 응답은 정상적인 응답과 다르게 접근해야 하는 것을 알게되었다.
`.catch(error => {
    console.log(error.response)
})` 에러객체의 response 를 접근하면 일반 응답과 같은 결과값을 얻을 수 있다.

아래는 수정한 클라이언트 코드이다.
```js
axios
  .post(`${process.env.REACT_APP_ENDPOINT_URL}/users/email`, { email })
  .then(({ data: { message }, status }) => {
     if (status === 200) {
       resolve({ result: true, message });
     } else {
       resolve({ result: false, message });
     }
  })
  .catch(err => {
    resolve({ result: false, message: err.response.data.message });
  });
```

