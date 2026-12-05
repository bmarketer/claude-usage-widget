# Claude Code 사용량 위젯 (macOS · Windows)

Claude Code를 쓰다 보면 **"지금 얼마나 썼더라?"** 하고 설정 화면을 들락거리게 되죠.
그 번거로움을 없애고 싶어서, 사용량을 바탕화면에 띄워 두는 작은 위젯을 만들었어요.

**세션 5시간 · 주간 · 모델별 · 추가 크레딧**까지, 맥과 윈도우에서 한눈에 볼 수 있답니다.

**그럼 설치부터 함께 살펴보시죠 0.<**

## 01. 설치, 붙여 넣기 한 번이면 끝

준비물은 딱 하나, **Claude Code 로그인**이에요. 터미널에서 `claude`를 한 번 실행해 로그인해 두면 됩니다.

### 맥 (Apple Silicon, macOS 13 이상)

터미널에 아래 한 줄을 붙여 넣으세요.

```
curl -fsSL https://raw.githubusercontent.com/bmarketer/claude-usage-widget/main/install.sh | bash
```

처음 실행하면 키체인 접근을 물어볼 텐데요. **"항상 허용"** 을 눌러 주세요. Claude Code 로그인 정보를 읽기 위해서예요.

### 윈도우 (10·11, 64비트)

PowerShell에 아래 한 줄을 붙여 넣으면 됩니다.

```
irm https://raw.githubusercontent.com/bmarketer/claude-usage-widget/main/install.ps1 | iex
```

직접 받고 싶다면 [Releases](../../releases/latest)에서 `ClaudeUsageWidget-win-x64.exe`를 받아 실행하세요.
"Windows의 PC 보호" 창이 떠도 놀라지 마세요. 서명하지 않은 개인 프로젝트라 뜨는 창이니, **추가 정보 → 실행**을 누르면 돼요.

## 02. 사용법, 띄워 두기만 하세요

- **아이콘**: 메뉴바(맥) · 트레이(윈도우) 아이콘을 클릭하면 보이고 숨겨져요. 우클릭하면 크기·자동 시작·종료 메뉴가 나오죠.
- **세션 %**: 맥은 메뉴바 아이콘 옆에 바로 떠요. 85%를 넘으면 `91%!`처럼 느낌표가 붙고요. 우클릭 메뉴에서 끌 수도 있어요.
- **크기 조절**: 오른쪽 아래 모서리를 끌거나 ⌘(Ctrl) `−` `+` `0`. 0.8~1.4배까지 돼요.
- **자세히**: 아래 띠의 "자세히"를 누르면 모든 지표가 펼쳐져요. 핀 버튼은 항상 위 고정이에요.
- **알림**: 한도가 **90%·95%·100%** 에 닿으면 리셋 구간마다 한 번씩만 알려줘요. 맥은 화면 오른쪽 위 배너, 윈도우는 알림이에요.

## 03. 내 정보는 안전할까요?

로그인 정보를 읽는다고 하면 가장 먼저 걱정되는 부분이죠. 위젯이 하는 일은 이게 전부예요.

- 로그인 토큰은 내 컴퓨터(맥 키체인 · 윈도우 `%USERPROFILE%\.claude`)에서 읽어
  **Anthropic 서버(`api.anthropic.com`)로만** 보내요. 다른 곳으로 보내거나 따로 저장하지 않아요.
- 통신하는 곳은 딱 두 군데뿐이에요.
  - `api.anthropic.com`: 2분마다 사용량 조회(위젯 이름을 밝힌 `User-Agent`로, 거절되면 간격을 늘려요)
  - `api.github.com`: 하루 한 번 새 버전이 있는지 확인(사용자 정보 없이 버전 번호만)
- 사용 기록·통계는 수집하지 않아요. 소스를 모두 공개해 뒀으니 직접 확인해 보셔도 좋아요(`src/main/usage.js`, `src/main/token.js`).
- 설치 스크립트는 내려받은 파일을 Release의 체크섬(`SHA256SUMS.txt`)과 대조해요.

## 04. 업데이트 · 삭제

- **업데이트**: 설치 명령을 한 번 더 실행하면 끝이에요.
- **삭제(맥)**: `curl -fsSL https://raw.githubusercontent.com/bmarketer/claude-usage-widget/main/install.sh | bash -s -- --uninstall`
- **삭제(윈도우)**: 설정 → 앱 → 설치된 앱 → "사용량" 제거

## 05. 자주 묻는 것

- **"Claude Code 로그인이 필요해요"가 떠요** → 터미널에서 `claude`를 실행해 로그인하고, 위젯의 "다시 확인"을 눌러 주세요.
- **"로그인이 만료됐어요"** → Claude Code를 한 번 실행하면 갱신돼요. 위젯은 토큰을 직접 갱신하지 않거든요.
- **인텔 맥은요?** 아쉽지만 지금은 Apple Silicon(M1 이상)만 지원해요.

---

## 개발

```
npm install && npm test   # 순수 로직 테스트
npm start                 # 위젯 실행
npm run dist:mac          # 맥: dist/mac/사용량.app (순정 Electron 복사 방식)
npm run dist:win          # 윈도우: electron-builder NSIS (윈도우에서 실행)
# 배포: package.json 버전을 올리고 git tag vX.Y.Z && git push --tags → Actions가 맥·윈도우 빌드 후 Release 생성
```

라이선스: MIT (Pretendard 글꼴은 SIL OFL 1.1)
