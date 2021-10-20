## git hook

- pre-commit hook : staging 파일에 대해 eslint, prettier 검사 적용 및 fix
- prepare-commit-msg : 브랜치 이름에서 Feat/Fix/Refactor 여부와 이슈번호를 추출해 커밋메시지 제목에 미리 만들어줌.
- commit-msg : 커밋 메시지에 이슈번호(ex. (#136) )가 있는지 확인

pre-commit, commit-msg 훅에서 거절되는 커밋은 커밋되지 않습니다.