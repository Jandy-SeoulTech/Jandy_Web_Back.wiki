## ERD 설계

- [ERD 문서 다운로드](https://github.com/Jandy-SeoulTech/Jandy_Web_Back/files/7374776/erd.pdf)

## ORM

- prisma (MySQL)

![image](https://user-images.githubusercontent.com/50164778/137951191-ed72dd02-6400-449e-9493-65b767d99ae9.png)

### 1. users Table (사용자)

|칼럼|타입|옵션|설명|
|----|----|------|---------|
|id|INT|PK|사용자의 고유ID|
|email|VARCHAR(30)|NOT NULL, Unique|사용자의 이메일|
|password|VARCHAR(200)|NOT NULL, Unique|사용자의 비밀번호(암호화)|
|createdAt|DATETIME(3)||가입 날짜|
|updatedAt|DATETIME(3)||수정 날짜|
|provider|VARCHAR(191)||OAuth 정보|

### 2. auth Table (local 인증)

|칼럼|타입|옵션|설명|
|----|----|------|---------|
|id|INT|PK|auth 고유ID|
|email|VARCHAR(30)||사용자의 이메일|
|auth|VARCHAR(191)||인증 번호|
|createdAt|DATETIME(3)||생성 날짜|
|updatedAt|DATETIME(3)||수정 날짜|



### 3. profiles Table (프로필)

-user Table 과 1:1 관계

|칼럼|타입|옵션|설명|
|----|----|------|---------|
|id|INT|PK|프로필 고유ID|
|department|VARCHAR(50)||사용자의 소속|
|introduce|TEXT||자기 소개|
|createdAt|DATETIME(3)||생성 날짜|
|updatedAt|DATETIME(3)||수정 날짜|
|userId|INT|FORIGNKEY|사용자의 id를 참조하는 외래키|
|profileImage|TEXT||프로필 이미지를 저장한 주소|

### 4. well_talents Table (잘하는 재능)

- profile Table 과 1:n 관계

|칼럼|타입|옵션|설명|
|----|----|------|---------|
|id|INT|PK|잘하는 재능 고유ID|
|contents|VARCHAR(191)||잘하는 재능|
|profileId|INT|FOREIGN|프로필을 참조하는 외래키|
|createdAt|DATETIME(3)||생성 날짜|
|updatedAt|DATETIME(3)||수정 날짜|

### 5. interest_talents Table (관심 재능)

- profile Table 과 1:n 관계

|칼럼|타입|옵션|설명|
|----|----|------|---------|
|id|INT|PK|관심 재능 고유ID|
|contents|VARCHAR(191)||관심 재능|
|profileId|INT|FOREIGN|프로필을 참조하는 외래키|
|createdAt|DATETIME(3)||생성 날짜|
|updatedAt|DATETIME(3)||수정 날짜|


### 6. follow Table (팔로우)

- primary key : followKey = [followerId,followingId]

|칼럼|타입|옵션|설명|
|----|----|------|---------|
|followerId|INT|FOREIGN|참조하는 팔로워 user ID|
|followingId|INT|FOREIGN|참조하는 팔로윙 user ID|
|createdAt|DATETIME(3)||생성 날짜|
|updatedAt|DATETIME(3)||수정 날짜|

### 7. channels Table (채널)
### 8. tags Table (태그 [채널, 아카이브])
### 9. channel_tags Table (채널 태그)
### 10. categories Table (카테고리)
### 11. channel_categories Table (채널 카테고리)
### 12. ban Table (밴)
### 13. participant Table (채널 참여자)
### 14. channel_like Table (채널 좋아요)
### 15. posts Table (게시글)
### 16. comments Table (댓글 [게시글,아카이브])
### 17. attention Table (게시글 관심 사용자)
### 18. channel_rooms Table (채널 룸)
### 19. room_users Table (채팅 참가 사용자)
### 20. chat_messages Table (채팅 메시지)
### 21. reviews Table (리뷰)
### 22. archives Table (아카이브)
### 23. archive_tags Table (아카이브 태그)
### 24. archive_like Table (아카이브 좋아요)
### 25. images Table (이미지)
