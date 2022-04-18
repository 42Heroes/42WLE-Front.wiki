## 새로운 팀원
jojoo - 오전 10시 도착 ~ 오후 10시 떠남

## 그라운드 룰

- 시간
  - 데일리 미팅은 평일 오전 10시, 오후 5시엔 마무리 미팅을 진행합니다!
  - 매주 금요일 오후 5시에는 회고를 진행합니다!
- 스크럼 마스터는 하루씩 돌아가면서: 스크럼 마스터가 미팅 내용 wiki에 올리기
- 기억을 믿지말자, 기록을 믿자!
- 주말 개발은 자유
  - 개발 시작 전에 팀원들에게 미리 내용 알리기
  - 작업 내용은 PR에 기록하기
- github projects, issues, PR 자세하게 기록하기
  - issue 올릴 때는 해당하는 라벨 적용하기
- 기능 구현하면서 공부한 내용 서로 **공유**하기
- 데일리 미팅에서는 그날 작업해야 할 이슈 공유, 마무리 미팅에서는 그날 작업한 이슈과 다음에 할일 정리

### 커밋 관리

- Feat: 새로운 기능을 추가할 경우
- Fix: 버그를 고친 경우
- Docs: 문서 수정한 경우
- Design: CSS 등 사용자 UI 디자인 변경
- Style: 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우 (비즈니스 로직 변경 x)
- Refactor: 프로덕션 코드 리팩토링
- Test: 테스트 추가, 테스트 리팩토링 (비즈니스 로직 변경 x)
- Chore: 빌드 테스크 업데이트, 패키지 매니저 설정할 경우 (비즈니스 로직 변경 x)

### PR 룰

- PR Reviewer 팀원 전체 지정, 리뷰 후 merge
  - merge 는 최소 2명 approve 후 진행
- 관련된 issue no closes 추가하기 (관련해서 깃허브 issue, PR 템플릿 업데이트 예정)
- 코드리뷰
  - 3시 전에 올라온 PR 은 당일 진행
  - 이후에 올라온 PR 은 명일에 진행

### 브랜치 룰

- main: 배포용
- dev: 개발 통합용
- feature: 개별 기능구현
- 기능 구현 후 feature에 push, dev에 PR, 그 후 merge 진행합니다.

### 코딩컨벤션

- airbnb 코딩 컨벤션 적용
- 커밋 전 Husky 로 검사 후 커밋
- 기본적으로 camelCase 사용, **but** 컴포넌트 파일의 첫글자는 대문자 ex) Modal.tsx
- 컴포넌트 반환 함수를 제외한 모든 함수는 화살표 함수 사용



## 기술스택

[기술 선택 이유](추후 추가 예정)

### 프론트앤드

- Typescript
- Next.js - code split
- React-query - 데이터 fetch
- WebRTC - 영상통화
- Socket.io - webRTC 연결 용도, 채팅
- Recoil - 전역 상태 관리
- Styled-components - CSS in JS
- Jest or React testing library - 단위테스트
- Cypress - E2E테스트
- MSW - MockData
- ESLint - 코딩컨벤션
- StyleLint - 코딩컨벤션
- Prettier - 포멧팅

### 백앤드

- Typescript
- Nest.js or node.js
- WebRTC - 영상통화
- Socket.io - webRTC 연결 용도, 채팅
- MongoDB - 데이터베이스
- Mongoose - 데이터베이스 ORM
- ESLint - 코딩컨벤션
- Prettier - 포멧팅

### 배포

- AWS EC2
- Docker
- nginx

### CI/CD

- github actions