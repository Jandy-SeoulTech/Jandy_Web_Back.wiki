## ERD 설계
- ERD 이미지
![JandyWeb](https://user-images.githubusercontent.com/38745815/139816475-1aa5928e-9727-4aa7-b431-1b5288a83a62.png)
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

- user Table 과 1:1 관계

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

|칼럼|타입|옵션|설명|
|----|----|------|---------|
|id|INT|PK|채널 고유ID|
|name|VARCHAR(191)||채널이름|
|introduce|TEXT||채널 소개|
|createdAt|DATETIME(3)||생성 날짜|
|updatedAt|DATETIME(3)||수정 날짜|
|adminId|INT|FORIGNKEY|사용자의 id를 참조하는 외래키|
|channelImage|TEXT||채널 이미지를 저장한 주소|

### 8. tags Table (태그 [채널, 아카이브])

|칼럼|타입|옵션|설명|
|----|----|------|---------|
|id|INT|PK|태그 고유ID|
|name|VARCHAR(191)||태그 이름|
|introduce|TEXT||태그 소개|
|createdAt|DATETIME(3)||생성 날짜|
|updatedAt|DATETIME(3)||수정 날짜|

### 9. channel_tags Table (채널 태그)

|칼럼|타입|옵션|설명|
|----|----|------|---------|
|channelId|INT|FOREIGN|참조하는 채널 ID|
|tagId|INT|FOREIGN|참조하는 태그 ID|
|createdAt|DATETIME(3)||생성 날짜|
|updatedAt|DATETIME(3)||수정 날짜|

### 10. categories Table (카테고리)

### 11. ban Table (밴)

|칼럼|타입|옵션|설명|
|----|----|------|---------|
|userId|INT|FOREIGN|참조하는 사용자 ID|
|channelId|INT|FOREIGN|참조하는 채널 ID|
|createdAt|DATETIME(3)||생성 날짜|
|updatedAt|DATETIME(3)||수정 날짜|

### 12. participant Table (채널 참여자)

|칼럼|타입|옵션|설명|
|----|----|------|---------|
|userId|INT|FOREIGN|참조하는 사용자 ID|
|channelId|INT|FOREIGN|참조하는 채널 ID|

### 13. channel_like Table (채널 좋아요)

|칼럼|타입|옵션|설명|
|----|----|------|---------|
|userId|INT|FOREIGN|참조하는 사용자 ID|
|channelId|INT|FOREIGN|참조하는 채널 ID|
|createdAt|DATETIME(3)||생성 날짜|
|updatedAt|DATETIME(3)||수정 날짜|

### 14. posts Table (게시글)

|칼럼|타입|옵션|설명|
|----|----|------|---------|
|id|INT|PK|포스트 고유ID|
|title|VARCHAR(191)||포스ㅡ제목|
|status|ENUM||[Notice,Open,Reservation,Close,Clear,Archived] 중 가능|
|content|TEXT||포스트 내용|
|createdAt|DATETIME(3)||생성 날짜|
|updatedAt|DATETIME(3)||수정 날짜|
|reservedAt|DATETIME(3)||재능 공유 예약 시간 설정|
|adminId|INT|FORIGNKEY|사용자의 id를 참조하는 외래키|
|channelId|INT|FORIGNKEY|채널의 id를 참조하는 외래키|

### 15. comments Table (댓글 [게시글,아카이브])

|칼럼|타입|옵션|설명|
|----|----|------|---------|
|id|INT|PK|댓글 고유ID|
|content|TEXT||댓글 내용|
|authorId|INT|FORIGNKEY|사용자의 id를 참조하는 외래키|
|postId|INT|FORIGNKEY|게시글의 댓글일 경우, 포스트의 id를 참조하는 외래키|
|archiveId|INT|FORIGNKEY|아카이브 댓글일 경우, 아카이브의 id를 참조하는 외래키|
|createdAt|DATETIME(3)||생성 날짜|
|updatedAt|DATETIME(3)||수정 날짜|

### 16. attention Table (게시글 관심 사용자)

|칼럼|타입|옵션|설명|
|----|----|------|---------|
|userId|INT|FOREIGN|참조하는 사용자 ID|
|postId|INT|FOREIGN|참조하는 포스트 ID|
|createdAt|DATETIME(3)||생성 날짜|
|updatedAt|DATETIME(3)||수정 날짜|


### 17. channel_rooms Table (채널 룸)

|칼럼|타입|옵션|설명|
|----|----|------|---------|
|id|INT|PK|채널 룸 고유ID|
|status|ENUM||[Open,Reservation,Close,Archived] 중 가능|
|name|VARCHAR(191)|NOT NULL|채널룸제목|
|createdAt|DATETIME(3)||생성 날짜|
|updatedAt|DATETIME(3)||수정 날짜|
|reservedAt|DATETIME(3)||재능 공유 예약 시간 설정|
|userId|INT|FORIGNKEY|사용자의 id를 참조하는 외래키|
|channelId|INT|FORIGNKEY|채널의 id를 참조하는 외래키|
|postId|INT|FORIGNKEY|포스트의 id를 참조하는 외래키|

### 18. room_users Table (채팅 참가 사용자)

|칼럼|타입|옵션|설명|
|----|----|------|---------|
|userId|INT|FOREIGN|참조하는 사용자 ID|
|channelId|INT|FOREIGN|참조하는 채널 ID|
|status|VARCHAR(191)||참여자의 상태|

### 19. chat_messages Table (채팅 메시지)

|칼럼|타입|옵션|설명|
|----|----|------|---------|
|id|INT|PK|채팅 고유ID|
|status|VARCHAR(191)||리뷰 상태|
|content|TEXT||채팅 내용|
|sendUserId|INT|FORIGNKEY|사용자의 id를 참조하는 외래키|
|answerdId|INT|FORIGNKEY|답장 채팅의 id를 참조하는 외래키|
|channelRoomId|INT|FORIGNKEY|채널 룸의 id를 참조하는 외래키|
|channelId|INT|FORIGNKEY|채널의 id를 참조하는 외래키|
|createdAt|DATETIME(3)||생성 날짜|
|updatedAt|DATETIME(3)||수정 날짜|

### 20. reviews Table (리뷰)

|칼럼|타입|옵션|설명|
|----|----|------|---------|
|id|INT|PK|리뷰 고유ID|
|content|TEXT||리뷰 내용|
|reviewedUserId|INT|FORIGNKEY|리뷰받는 사용자의 id를 참조하는 외래키|
|reviewerId|INT|FORIGNKEY|리뷰하는 사용자의 id를 참조하는 외래키|
|channelId|INT|FORIGNKEY|채널의 id를 참조하는 외래키|
|createdAt|DATETIME(3)||생성 날짜|
|updatedAt|DATETIME(3)||수정 날짜|

### 21. archives Table (아카이브)

|칼럼|타입|옵션|설명|
|----|----|------|---------|
|id|INT|PK|아카이브 고유ID|
|title|VARCHAR(191)||아카이브 제목|
|status|ENUM||[Private,Public] 중 가능|
|content|TEXT||포스트 내용|
|createdAt|DATETIME(3)||생성 날짜|
|updatedAt|DATETIME(3)||수정 날짜|
|ownerId|INT|FORIGNKEY|소유자의 id를 참조하는 외래키|
|channelId|INT|FORIGNKEY|채널의 id를 참조하는 외래키|
|postId|INT|FORIGNKEY|포스트의 id를 참조하는 외래키|

### 22. archive_tags Table (아카이브 태그)

|칼럼|타입|옵션|설명|
|----|----|------|---------|
|archivedId|INT|FOREIGN|참조하는 아카이브 ID|
|tagId|INT|FOREIGN|참조하는 태그 ID|
|createdAt|DATETIME(3)||생성 날짜|
|updatedAt|DATETIME(3)||수정 날짜|

### 23. archive_like Table (아카이브 좋아요)

|칼럼|타입|옵션|설명|
|----|----|------|---------|
|userId|INT|FOREIGN|참조하는 사용자 ID|
|archiveId|INT|FOREIGN|참조하는 아카이브 ID|
|createdAt|DATETIME(3)||생성 날짜|
|updatedAt|DATETIME(3)||수정 날짜|

### 24. images Table (이미지)

|칼럼|타입|옵션|설명|
|----|----|------|---------|
|id|INT|PK|이미지 고유ID|
|src|TEXT||이미지 저장 경로|
|postId|INT|FORIGNKEY|포스트의 id를 참조하는 외래키|
|archiveId|INT|FORIGNKEY|아카이브 id를 참조하는 외래키|
|createdAt|DATETIME(3)||생성 날짜|
|updatedAt|DATETIME(3)||수정 날짜|