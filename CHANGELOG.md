# Changelog

## [1.2.0](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/compare/v1.1.0...v1.2.0) (2026-12-07)


### ✨ 새로운 기능

* CI 워크플로 및 셸 스크립트 검사 추가 ([bc72585](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/bc72585ac11544d83648634c99dbef0bb3643b00))
* Gemini API 기반 PR 초안 생성 ([150de6d](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/150de6dcc2a0f2cfa1cb0873329018272dda293a))
* PR 대상 브랜치에 맞는 제목 형식 검사 ([49c978d](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/49c978dc0e047f8746bf584d330b0fc040855179))
* PR 변경 내용 수집 기능 추가 ([c50d570](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/c50d570f5eedb51d718ad9a73adb66ea8b4d22f8))
* PR 설명 자동화 발표 페이지 추가 ([ab307d6](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/ab307d6ba4c2befbdac001cb4195aa7715f44395))
* PR 실패 알림과 문서 자동 배포 추가 ([02873ad](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/02873adb2d6ec49a0253545810e380ab52f48f48))
* PR 이벤트에 Gemini 요약 자동화 연결 ([d8c84c6](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/d8c84c6f875e4e391f1f9e4ba7a7ce36e5579ca9))
* 머지 전 Gemini 초안 미리보기 검증 추가 ([b600c28](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/b600c28f818d30d13d06ce519198888d195e6266))
* 발표 자료에 실제 Gemini 프롬프트 추가 ([4ef9636](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/4ef96363712b152d2d03073f2016fa025d7079f2))
* 변경 파일에 따라 CI 검사 선택 실행 ([ae4876a](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/ae4876a5cec3502f533878c38ed730c223e00f81))
* 작성자 내용을 보존하는 PR 본문 생성 ([c029609](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/c029609e1bd25a2c5fa7a9c78c661a04d12ef30a))


### 🐛 버그 수정

* Gemini 요약 응답 지연과 시간 초과 처리 개선 ([54ba7ad](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/54ba7ad0678d1a43c5fe8d47cfd0ab746b46f857))
* Gemini 일시 오류 응답 재시도 ([5128e2c](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/5128e2c23ad444198f4beb5ff8f3e34d2cf88713))
* Gemini 호출 전 PR 본문 마커 검사 ([3487f77](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/3487f7796ebb1cb04014b2769fd0f1a3d562ca20))
* PR 검사 대상과 Pages 배포 범위 정리 ([3d1a77e](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/3d1a77edc414d4f449266f621d1e7e68ab4a0cae))
* PR 댓글 작업에 pull request 쓰기 권한 지정 ([2e2c39f](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/2e2c39fd8c1dd99f24d35d8684833fe10facf232))
* PR 요약에 구체적인 로직 변경을 설명하도록 개선 ([3e7a9e2](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/3e7a9e27af72427c053d5d8ea4a97f49a56f0cb8))
* 릴리즈 PR을 자동 요약 대상에서 제외 ([e75cbb3](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/e75cbb32edc88db7ab768111ef8fe6b7fc08b499))
* 무료 모델 접근 사전 확인과 경량 모델 설정 안내 ([623a200](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/623a200ba4ac274e4f013640090b9418837762c5))


### ♻️ 리팩토링

* PR CI 실행 조건과 파일 분류 정리 ([e6253e4](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/e6253e481fc865eeb1bd74fbca26580c76f0e3d1))


### 📝 문서

* AI 자동 생성용 PR 양식 추가 ([c839e55](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/c839e55f8e6066a692c62ef1a21e1b56a4c73cbf))
* CI 구성 및 검증 과정 문서화 ([f0bcf3a](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/f0bcf3a7d9cba19b4f9957420455f0e6203290b4))
* PR 실패 댓글 및 복구 검증 결과 기록 ([7aa724d](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/7aa724d35bb79056f85e9467f35fe054449afbc5))
* PR 요약 자동화 설정과 검증 순서 정리 ([3ce3968](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/3ce39683e3677a2e372c81785870d83af2aa9054))
* PR 재실행 조건 명확히 설명 ([f3a9bf7](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/f3a9bf746f47034c13e937f61dedddf268da2ac6))
* 머지 전 실제 검증 결과와 API 402 오류 기록 ([a38fc59](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/a38fc590470ea75a4735dd931f24397f8cdd1351))
* 무료 Gemini 실제 초안 생성 검증 결과 기록 ([8d66547](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/8d665470aaf490e7d06aefb2a701f479d5f7a424))
* 문서 변경 시 CI 검사 생략 결과 기록 ([dd51761](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/dd51761ee0235cac79b95f0919f16923a4e0564f))
* 발표 페이지 접속 링크와 공개 범위 안내 ([092e5cc](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/092e5ccac577e302b08ff57cad4bc933bf2fb0bb))
* 실제 PR 본문 저장과 갱신 검증 결과 기록 ([5979d58](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/5979d58288653de045b9e40102462fad9b039274))
* 실제 PR 이벤트 생성과 갱신 검증 결과 기록 ([19c7e80](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/19c7e80becce9fc06dbef790680e6d67a8abdf6c))

## [1.1.0](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/compare/v1.0.0...v1.1.0) (2026-11-15)


### ✨ 새로운 기능

* squash merge 된 PR 의 개별 커밋을 릴리즈 노트에 반영 ([1f715f6](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/1f715f6855fdd9cfeb73d295f4990301b2a567ee))


### ♻️ 리팩토링

* squash 커밋 목록 블록을 PR 본문에서 보이지 않게 주석으로 감싸기 ([eff24e0](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/eff24e07d9785b26a443d436e726d3625fffa41a))


### 📝 문서

* squash merge 지원 문서 및 발표 자료 반영 ([27b9db1](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/27b9db1f0a78ae6918371d7060db508f1646ab24))

## 1.0.0 (2026-11-11)


### ✨ 새로운 기능

* PR 이벤트 디스코드 알림 워크플로우 추가 ([6493fee](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/6493feed0d9a4b66307a0fc80baf754f168456d4))
* release-please 릴리즈 자동화 및 디스코드 릴리즈 알림 추가 ([ac6b311](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/ac6b311ea0b152aed4aa2f53311a467cb5aafb2a))
* 닫힌 PR 스레드 보관 및 기존 스레드 백필 워크플로우 추가 ([40fc068](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/40fc0685e2fb420e9bd8cc4ffda2071b138d8ade))
* 디스코드 embed 메시지 생성 및 유저 멘션 매핑 추가 ([e045060](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/e04506056a6ac27b9b547e24a3b1f6ec41129cc3))
* 디스코드 웹훅 전송 및 rate limit 재시도 추가 ([48934d3](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/48934d383739d41cb457ab2124a178bdf93f66dd))
* 리뷰 대기 PR 에 다른 리뷰어의 변경 요청도 함께 표시 ([f6672ef](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/f6672efcfd396ea0d12a6a53231a048b4434d205))
* 리뷰 상태 기반 PR 분류 로직 추가 ([95b0ebd](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/95b0ebd193a7d3cea954bc4efb3e0fa7725f3471))
* 열린 PR 조회 및 draft/라벨/제목/경과시간 필터 추가 ([fa60b7c](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/fa60b7c39bdff2530b1c168268b7f7e87c1dfa18))
* 워크플로 실패 시 디스코드 알림 추가 ([3048ba4](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/3048ba4dd5920e25d65b0a14313dc5fde470b839))
* 커밋 컨벤션 검사 워크플로우 및 commit-msg 훅 추가 ([ec443d2](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/ec443d231c0910716e08e2309374d4cde3ad5334))


### 🐛 버그 수정

* env BOT_NAME 값을 변경해 봇 표시 이름이 반영되도록 수정 ([e39d93b](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/e39d93b80045c15e37c10ff3cd9ae1bdc6700d13))
* PR [#11](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/issues/11) 코드리뷰 반영 ([c6f505a](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/c6f505afc6149fee748d95497afc49f39a8d6bdf))
* 디스코드 메시지에서 PR 제목 이스케이프 문자가 노출되는 문제 수정 ([e244994](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/e24499407418151f0ff794c1ad50b766847e5dfe))
* 리뷰 재요청 시 스레드 멘션 누락 수정 ([f0574a1](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/f0574a1ede11d08a42f1406e9bbce28c4bf5e628))
* 릴리즈 PR 생성에 개인 토큰 사용 ([f4ffff9](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/f4ffff90f9f3417ff6f2cba707937924fe774cd1))
* 메타데이터 저장 실패 후 재실행 시 디스코드 카드 중복 생성 방지 ([a2e3cb3](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/a2e3cb31e15aacced05f41348aa9684026df811a))
* 커밋 컨벤션 검사를 base 브랜치 규칙으로 실행하고 조회 실패 시 실패 처리 ([1147e0c](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/1147e0c5ea02b7923f00ef7b66599bd492be9ac3))


### ♻️ 리팩토링

* 스레드 멤버 추가를 작성자·리뷰어로 한정 ([c67531f](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/c67531fe127987fa4230d513f2761b42e952cab0))


### 📝 문서

* add README and PR template ([9926475](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/99264756beabf22d68506bcb847cbbe459460b33))
* 디스코드 PR 봇 발표 자료 추가 ([be711aa](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/be711aa3de2ef8a44aecba4846cba8f2b7f28322))
* 디스코드 PR 봇 설정 가이드 추가 ([28eadeb](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/28eadeb3f272ef3338f15f0c8dd135f70eb739de))
* 리뷰 재요청 알림 문서 및 발표 자료 반영 ([f867575](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/f867575a400ea142def3975f924c5f09bcef4ae8))
* 릴리즈 PR 과 리마인드 봇 연동 주의사항 추가 ([93fbb14](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/93fbb14871a0d61071d99d72615db76cea67b331))
* 릴리즈 알림 워크플로우 주석 실제 동작에 맞게 수정 ([2597280](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/25972803607f312f54db23db1d5fdd08e27f6c91))
* 발표 자료 트러블슈팅 내용 최신화 ([400e47b](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/400e47bc7c8171661d790204726031e8325a299e))
* 스레드 보관 동작 문서 및 발표 자료 반영 ([75fc1aa](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/75fc1aa6ac66ebacaa8ecb26f5f364570bfb6446))
* 중간 실패 복구 동작 문서 및 발표 자료 반영 ([f22f816](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/f22f816eab7a39ce4f599b1fd84feb5ed993a43e))
* 커밋 컨벤션 및 릴리즈 가이드 추가 ([f85e7cd](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/f85e7cd6ffede1aff59f20077b6f97f5e189da7e))
* 커밋 컨벤션 및 릴리즈 발표 자료 추가 ([263af10](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/commit/263af10fd0d4547287e7b05a8cd20696f853f5f0))
