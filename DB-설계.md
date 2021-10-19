## ERD 설계

- [ERD 문서 다운로드](https://github.com/Jandy-SeoulTech/Jandy_Web_Back/files/7374776/erd.pdf)

## ORM

- prisma (MySQL)

![image](https://user-images.githubusercontent.com/50164778/137951191-ed72dd02-6400-449e-9493-65b767d99ae9.png)

### 1. users Table (사용자)

|칼럼|타입|옵션|설명|
|----|----|------|---------|
|id|INT|PK|사용자의 고유ID|
|email|VARCHAR(30)|NOT NULL|사용자의 이메일|
|password|VARCHAR(200)|NOT NULL|사용자의 비밀번호(암호화)|
|createdAt|DATETIME(3)||가입 날짜|
|updatedAt|DATETIME(3)||수정 날짜|
|provider|VARCHAR(191)||OAuth 정보|
