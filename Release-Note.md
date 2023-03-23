# v1.1 - v1.3

팀 프로젝트로 진행된 버전이며, CRUD를 비롯한 기본 API가 구현되어 있습니다.
백엔드 서버 및 이미지 저장소는 로컬에 구성하고, 프론트는 netlify에 배포하여 구성하였습니다.

아키텍처


# v1.1.0
2022-09-23

## 주요 내용
- 소셜 로그인 및 회원가입
- 게시글 및 질문, 답변 CRUD
- 게시글 목록 필터링 조회
- 게시글 북마크
- 게시글 포지션 지원, 수락, 거절
- 다른 회원 좋아요

## 상세내용

### 회원

#### 소셜 로그인
- OAuth2 (google)
- 소셜 로그인 후 추가 회원가입

#### 회원가입
- 회원 정보 입력
- 닉네임 유효성 검사

#### 마이페이지 조회
- 회원 프로필 수정
- 회원 탈퇴
- 다른 회원 마이페이지
- 다른 회원 좋아요

#### 마이쥬씨
- 내가 쓴 글
- 내가 참여중인 게시글 (지원이 수락된 게시글)
- 내가 지원 중인 게시글
- 내가 북마크한 게시글

### 게시글
- 게시글 작성
- 게시글 수정, 삭제
- 사용자는 게시글을 북마크
- 게시글 목록 조회 (필터링)

#### 게시글 상세
- 포지션 지원
- 일반 사용자는 특정 포지션에 지원
- 게시글 작성자는 지원자에 대한 지원 수락 및 거절

#### 질문 및 답변

- 게시글에 질문 및 답변 작성, 수정, 삭제


# v1.2.0
2022-09-30

## 수정사항 및 추가사항

### 프론트

- 서버와 API 통신한 뒤 응답을 통해 페이지 구성
- React query 사용하여 동적 업데이트
- 무한 스크롤
- 로그인 및 회원가입 이미지 업로드 구현

### 백엔드

- 이미지 업로드
- HTTPS 서버 구성
- CORS 설정
- 예외 처리 및 dto 유효성 검증
- 기타 버그 수정


# v1.3.0
2022-10-10

## 주요사항

### 프론트
- 로그인 및 회원가입 로직 (github, google)
- 유저 개인 정보 수정 기능
- 기술 스택 이미지 변경
- 기타 페이지 별 오류 및 버그 수정 (유효성 검사, 이미지 썸네일 미리보기, 기타 리팩토링)

### 백엔드
- HTTPS 통신 위한 로컬 SSL 인증서 발급 및 도메인 연결 
- github 소셜 로그인 추가
- 이미지 업로드 및 리사이즈, 유효성 검사
- 게시글 조회 시 필터링 수정 및 보강(status 추가)
- 기타 버그 및 발생하는 버그 수정

# from v2.x
개인적으로 업데이트 및 리팩토링을 진행하는 버전입니다.

v1과 비교해서 가장 크게 달라진 점은 다음과 같습니다.

- 로컬 서버에서 AWS 클라우드 서비스로 구성이 변경
- 알림 기능 추가 
- 유닛 테스트 및 slice, integration 테스트 코드 추가
- 기존 코드 변경 및 리팩토링 

# v2.1.1
2023-01-12

## 업데이트 내역

- SSE 기술을 활용한 알림 기능 구현 
- 기존 코드에 대해 JUnit, Mockito, Springboot test 활용한 유닛 테스트 및 integration 테스트 코드 추가 
- 관련 PR: [pr1](https://github.com/thom-droid/milktea-juse/pull/2), [pr2](https://github.com/thom-droid/milktea-juse/pull/4)

# v2.1.2
2023-02-14

## 업데이트 내역
- 코드 리팩토링 및 프로퍼티 파일 재정리
- 환경에 따른 CORS 허용 경로 설정 변경
- @TestConfiguration, @TestComponent 등 테스트에 필요한 컴포넌트 추가 및 테스트 코드 수정
- 소셜 로그인 관련 클래스 리팩토링 및 프로퍼티에서 코드로 얻어오도록 변경
- 관련 PR: [pr1](https://github.com/thom-droid/milktea-juse/pull/6), [pr2](https://github.com/thom-droid/milktea-juse/pull/11)

# v2.1.3
2023-02-27

## 업데이트 내역
- AWS로 서버 재구성 *여기는 관련 블로깅, 아키텍처는 readme에
- github actions, CodeDeploy를 통해 CI/CD 파이프라인 구축
- @TestPropertySource, @RecordApplicationEvents 활용하여 테스트 코드 수정 및 추가 작성
- 관련 PR: [pr1](https://github.com/thom-droid/milktea-juse/pull/14), [pr2](https://github.com/thom-droid/milktea-juse/pull/15)

# v2.1.4
2023-03-03

## 업데이트 내역
- 깃허브 소셜로그인 authorization 성공 후 애플리케이션에서 유저 정보를 깃허브로부터 받아올 때 null이 출력되던 버그 수정
- JWT 토큰 encryption key를 생성하는 컴포넌트 추가
- 관련 테스트 추가
- 관련 PR: [pr1](https://github.com/thom-droid/milktea-juse/pull/16), [pr2](https://github.com/thom-droid/milktea-juse/pull/18)

# v2.1.5
2023-03-15

## 업데이트 내역
- S3 버킷으로 이미지 업로드 위한 컴포넌트 추가
- 관련 서비스 레이어 리팩토링
- 유틸 클래스 (StringUtils) 추가
- integration, unit 테스트 코드 추가 
- 관련 PR: [pr1](https://github.com/thom-droid/milktea-juse/pull/20)


