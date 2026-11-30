# 0.7.14-beta Discord 추가 인증 안내 조사

2026-11-30, Discord Stable 옆에 `인증 호환 모드`가 표시되고 `Discord 추가 인증이 필요합니다` 팝업이 반복된 사례를 조사했다. 아래 시각은 한국 표준시다.

## 확인한 사실

- `NudeNyangDiscordTranslator.log`에는 12:28:47과 12:29:54에 `Discord verification detected; kind=account-verification`이 기록됐다. 두 줄 모두 엔진이 Discord 화면을 검사한 직후 남기는 기록이다. 팝업이 같은 상태를 다시 표시하는 것과 별개로 엔진이 두 번 감지했다.
- 첫 감지 뒤 12:28:55에는 `일반 Discord 전환 실패: 연결할 Discord 창을 먼저 선택하십시오.`가 기록됐다. 자동 선택 모드에서 대상 PID를 전달받지 못해 일반 Discord로 전환하지 못했다.
- `0.7.13-beta`와 `0.7.14-beta`의 `src-tauri/src/discord_verification.rs`와 `web/app.js`는 Git의 파일 해시가 각각 일치한다. `engine.rs`의 차이는 전송 통역에서 수정된 초안을 처리하는 코드에 있다. 인증 감지는 8월 22일 `0a23942`에서 도입되어 `0.6.0-beta`부터 포함됐다.
- Discord Stable의 렌더러 빌드 `681709`는 11월 29일 00:28부터 확인됐다. 11월 30일 12:29~12:30의 시작 기록은 모두 같은 빌드였고, 12:29:46에 실행된 업데이터도 이미 최신 상태라고 기록했다. Discord는 두 번째 감지 전 12:29:44에 `READY_SUPPLEMENTAL`을 받았고, 12:29:47에 채널로 이동했다. 해당 시각에 새 Windows 클라이언트가 설치됐거나 Discord가 계정 인증을 요구했다고 확인할 기록은 없었다. [Discord 11월 변경 내역](https://discord.com/blog/discord-update-november-19-2026) · [Discord 장애 이력](https://discordstatus.com/history)

## 안내를 띄우는 조건과 반복되는 이유

`src-tauri/src/discord_verification.rs`는 로그인·가입·인증 경로, 보이는 일회용 코드 입력칸, 모달 안의 전화번호 입력칸, 인증 문구가 포함된 보이는 모달을 모두 `account-verification`으로 분류한다. 실제 Discord의 계정 인증 요청은 이 값만으로 확인할 수 없다. CAPTCHA 표식은 별도 값인 `captcha`로 분류한다. [Discord 계정 인증 안내](https://support.discord.com/hc/en-us/articles/6181726888215-How-to-Verify-Your-Discord-Account)

엔진은 한 번 감지하면 해당 배포판의 번역 연결을 끊고 중지 상태를 설정에 저장한다. 이 상태에서 설정 화면이 새로 로드되거나 Discord 대상이 바뀌면 UI에서 같은 안내를 다시 표시할 수 있다. 재연결한 화면이 여전히 감지 조건에 해당하면 엔진도 다시 중지한다. 이 두 경로가 기존 코드에 있으며, 이번 기록에서 각각의 팝업을 어느 경로가 띄웠는지는 남아 있지 않다.

이번 사례에서 직접 확인된 원인은 앱의 기존 화면 감지기가 `account-verification` 조건에 두 번 반응한 것이다. 버전 비교에서 인증 경로 변경은 확인되지 않았다. Discord의 앞선 화면 변경이 감지 조건에 영향을 줬을 가능성은 남아 있다. 로그가 배포판이나 어떤 조건이 일치했는지 기록하지 않고 오래된 기록도 일부 순환 삭제되어, 당시 실제 인증 화면이었는지 오탐이었는지는 확정할 수 없다.

## 격리 재현

두 버전의 실제 감지 스크립트를 Git에서 읽어 격리 Chromium의 같은 HTML에 실행했다. 두 버전 모두 일반 채널과 숨겨진 CAPTCHA 표식에서는 감지하지 않았고, 일반 로그인 페이지, 인증 도움말을 언급하는 모달, 일반 연락처 전화번호 입력 모달, 실제 인증 안내를 모사한 모달에서는 `account-verification`을 반환했다. 보이는 CAPTCHA 표식은 두 버전 모두 `captcha`로 분류했다. 총 7개 사례의 결과가 일치했다. 앱이나 Discord에서 실제 인증을 새로 유발하거나 설정을 바꾸지 않았다.

- `node --test web/test/verification-mode.test.mjs`에서 인증 모드 검사 3개가 통과했다.
- `npm run test:e2e -- discord-focus.spec.mjs -g 'verification in one release|verification restart stays'`에서 배포판별 인증 중지와 인증 전환 대상 유지 검사 2개가 통과했다. Rust 컨트롤러와 격리 Chromium을 사용한 검사다.
