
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

# v2.1.6
2023-04-11

## 업데이트 내역
- 알림 기능 프론트에 표시되지 않던 문제 해결
- api 변경으로 인해 특정 페이지 렌더링 되지 않던 문제 해결 
- 알림 목록 불러오기 (토글)
- 리팩토링 (유틸 클래스 추가, 테스트 케이스) 
- 테스트 코드 
- 관련 PR: [pr1](https://github.com/thom-droid/milktea-juse/pull/49)

