### 📌 오늘 할 일

#### 1. 기획 내용 멘토링 받기
  - DB 종류 질문
    - 현재 형태에 SQL, NoSQL 중 적합한 DB 확인하기
  - 백엔드 개발 순서 및 테스팅 질문
  - Next.js 사용 시 EC2 위치에 따른 속도 차이, WebRTC 속도
    - 속도차이가 심하다면 CSR 의 정적파일로 빌드 후 AWS CloudFront 로 배포하는 방식 질문
    - 속도 괜찮다면 하나의 EC2 에 프론트앤드 서버, 백앤드 서버 배포 후 nginx 방식은 어떤지
  - 채팅 DB 저장 방식 질문
    > WebRTC 연결이 된 후부터는 peer to peer 로 데이터 전송이 가능하지만 데이터 동기화를 위해 DB 에 저장이 필요하다고 생각
    - webRTC(유저간) 와 함께 API(DB 저장을 위해) 찌르기 or socket.io 서버에 저장 후 유저에게 전달
  - 하나의 EC2 에 DB, socket adapter DB, Server 모두 해놓아도 괜찮을까요 or mongoDB atlas 나 dynamoDB 같은 클라우드DB 를 사용하는게 나을까요?
  - 대화 방 한 명 나갔을 때 해당 채팅룸 데이터는 어떻게 해야 할지
  - 데이터 fetch 시 오버헤드를 가장 적게 구성해야하는지?
    - 초기 채팅방 데이터 로딩 시

#### 2. Figma로 메인 페이지 디자인 잡기
