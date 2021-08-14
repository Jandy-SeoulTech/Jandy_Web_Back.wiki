## Validation 추가
- `express-validation` 사용

## 사용 이유
- 프론트에서 주는 요청 데이터에에 대해 validation을 해서 Service code의 에러 방지.

## 사용 방법
[express-vaildator.js 공식문서](https://express-validator.github.io/docs/index.html)

```js
// ...rest of the initial code omitted for simplicity.
const { body, validationResult } = require('express-validator');

app.post(
  '/user',
  // username must be an email
  body('username').isEmail(),
  // password must be at least 5 chars long
  body('password').isLength({ min: 5 }),
  (req, res) => {
    // Finds the validation errors in this request and wraps them in an object with handy functions
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
      return res.status(400).json({ errors: errors.array() });
    }

    User.create({
      username: req.body.username,
      password: req.body.password,
    }).then(user => res.json(user));
  },
);
```
위 처럼 미들웨어 형식으로 검사를 진행함.   
`validationResult(req)` 을 통해 검사를 진행해 errors가 있으면 검사 완료

## 간단 문법 정리
- `check([field, message])`
req의 body, cookies, headers, params, query에서 field로 지정한 값을 찾아서 검사를 진행함.
- 좀더 세분화해서 검사를 진행하려면
- `body([fields, message])`, `cookie([fields, message])`, `header([fields, message])`, `param([fields, message])`, `query([fields, message])`등이 있음.

### validation chain 종류들
-  `.exists(options)` -> field의 값이 있는지 검사.
-  `.isArray(options)` -> field의 값이 배열인지 검사, isObject, isString등 도 있음.
-  `.notEmpty()` -> 값이 있는지 검사, length 단위로 검사를 진행함. 
-  `.bail()`   
chain으로 여러 검사를 진행할때, 그 검사가 실패할 경우 `bail()`이 있으면 다음 chain의 검사를 진행하지 않음.   
excode  
```js
/// bail을 적용하면

body("email")
        .exists()
        .withMessage("이메일 값 필요")
        .bail()
        .isEmail()
        .withMessage("이메일 형식 불일치")
        .bail()
        .run(req);
/// 응답 값
        {
            "msg": "이메일 값 필요",
            "param": "email",
            "location": "body"
        }
------------------------
//적용 안하면
body("email")
        .exists()
        .withMessage("이메일 값 필요")
        // .bail()
        .isEmail()
        .withMessage("이메일 형식 불일치")
        // .bail()
        .run(req);
// 응답 값
        {
            "msg": "이메일 값 필요",
            "param": "email",
            "location": "body"
        },
        {
            "msg": "이메일 형식 불일치",
            "param": "email",
            "location": "body"
        }
// 기존 chain의 모든 검사를 실행함.
```

- `.run(req[, options])` -> 기존에 배열 형태 혹은 미들웨어에 직접 추가하는 방식이 아닌 미들웨어 함수로 따로 빼고 요청을 처리할때, run을 사용해 현재 req 객체를 반드시 검사하게 함.   
기존 방식
```js
Router.post("/",[Check("email").isEmail(),Check("qwer").exists()], (req,res,next)=> {
 const errors = validationResult(req);
    if (!errors.isEmpty()) {
      return res.status(400).json({ errors: errors.array() });
    }})
```
함수로 따로 분리
```js
const validationMiddleware = async (req,res,next) => {
   await Check("email").isEmail().run(req);
   await Check("qwer").exists().run(req);
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
      return res.status(400).json({ errors: errors.array() });
    }
   next()
}
Router.post("/",validationMiddleware, (req,res,next)=>{...});
// validationMiddlware 의 req 객체를 검사하도록 함.
```

- `.withMessage(message)` -> 이전 검사의 에러 메시지를 적용 가능.
```js
await body("email")
        .exists()
        .withMessage("이메일 값 필요")
        .bail()
        .isEmail()
        .withMessage("이메일 형식 불일치")
        .bail()
        .run(req);
```
```js
//응답
{
    "errors": [
        {
            "msg": "이름 값입력 필요",
            "param": "name",
            "location": "body"
        },
        {
            "msg": "이메일 값 필요",
            "param": "email",
            "location": "body"
        }
    ]
}
```

## 사용

- validation의 범위를 어디까지 해야 하는가?
- validation naming convention
- 실제 작성해봤는데 코드가 상당히 더럽다..

```js
export const CreateRequestValid = async (req, res, next) => {
    await check("userId")
        .notEmpty()
        .withMessage("userId가 존재하지 않습니다.")
        .bail()
        .isNumeric()
        .withMessage("userId에는 숫자가 들어와야 합니다.")
        .run(req);
    await check("department")
        .exists()
        .withMessage("deaprtment가 존재하지 않습니다")
        .bail()
        .isLength({ max: 20 })
        .withMessage("20자 이내 작성가능")
        .run(req);
    await check("introduce")
        .exists()
        .withMessage("introduce가 존재하지 않습니다")
        .bail()
        .isLength({ max: 300 })
        .withMessage("300자 이내 작성 가능")
        .run(req);
    await check("welltalent")
        .exists()
        .withMessage("welltalent가 존재하지 않습니다.")
        .run(req);
    await check("interesttalent")
        .exists()
        .withMessage("interesttalent가 존재하지 않습니다")
        .run(req);
    await check("src")
        .exists()
        .withMessage("src가 존재하지 않습니다.")
        .run(req);

    if (!(req.body.welltalent === null)) {
        await check("welltalent")
            .isArray()
            .withMessage("배열만 가능합니다.")
            .notEmpty()
            .withMessage("값이 없습니다.")
            .run(req);
        await check("welltalent.*")
            .trim()
            .notEmpty()
            .withMessage("값이 없습니다.")
            .isLength({ max: 10 })
            .withMessage("재능은 10자 이내로 작성해야 합니다.")
            .run(req);
    }
    if (!(req.body.interesttalent === null)) {
        await check("interesttalent")
            .isArray()
            .withMessage("배열만 가능합니다")
            .notEmpty()
            .withMessage("값이 없습니다.")
            .run(req);
        await check("interesttalent.*")
            .trim()
            .notEmpty()
            .withMessage("값이 없습니다.")
            .isLength({ max: 10 })
            .withMessage("재능은 10자 이내로 작성해야 합니다.")
            .run(req);
    }
    validationFunction(req, res, next);
};

```
... 오바다




