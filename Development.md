# 개발과 문서 관리

## 코드 검증

```bash
npm ci
node --check src/index.js
npm run lint
NODE_ENV=test node --test
```

전체 `npm test`는 Node suite 뒤에 모바일 Node/Swift 테스트도 수행하므로 macOS Xcode/Swift 환경이 필요합니다. Node suite만 통과한 결과를 전체 `npm test` 통과로 기록하지 않습니다.

CI는 main push와 PR에서 Node 24.21.0/24.x matrix, lint, 전체 테스트를 실행합니다. 별도 iOS job은 server/preview simulator build와 preview resource 포함 여부를 확인합니다. runner는 `self-hosted, personal-mac`입니다.

## 수정 위치 선택

환경 키를 추가할 때는 schema, typed 접근자, runtime 조립, `.env.example`을 함께 맞춥니다. API 변경은 route와 인증 allowlist를 같이 검토하고, 주문 변경은 멱등성·응답 유실·부분 체결·계좌 정합성 경계를 확인합니다. 모바일 flow 변경은 SwiftUI 화면뿐 아니라 server mode, route/query/body 계약도 맞춥니다.

비밀 값·`.env`·실제 계좌 원장·원시 로그를 커밋하지 않습니다. 보안 문제는 공개 이슈 대신 저장소의 `SECURITY.md`가 안내하는 비공개 경로로 신고합니다. 기여와 PR 기본 규칙은 `CONTRIBUTING.md`를 참고합니다.

## Wiki 수정

Wiki는 앱 저장소와 별도의 Git 저장소입니다.

```bash
git clone https://github.com/godekd3133/Coin-Pilot.wiki.git
cd Coin-Pilot.wiki
# Markdown 수정 후
 git add '*.md'
 git commit -m "docs: update CoinPilot wiki"
 git push
```

앱의 배포와 Wiki push는 별도 작업입니다. Wiki를 바꾸면 Home·sidebar의 링크, 코드 기준 revision, 명령·환경 키의 존재, source 링크를 함께 확인합니다. source link는 이 문서가 확인한 commit에 고정되어 있으며 최신 구현을 설명하도록 갱신할 때 revision도 갱신합니다.

## 유지 원칙

문서에는 실행 가능한 절차와 코드 계약을 적고, 서버 IP·계좌 금액·키·토큰·개인 장치 정보는 넣지 않습니다. 운영 증거는 시점과 환경을 표시합니다. 과거 audit의 “완료”나 계획의 “목표”를 현재 구현·배포 완료로 옮기지 않습니다.

현재 공개 source와 커밋되지 않은 작업이 다를 때는 공개된 source 기준 설명을 유지하고, 기능이 커밋되면 문서를 업데이트합니다.

## 확인한 소스

- [CONTRIBUTING.md](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/CONTRIBUTING.md)
- [SECURITY.md](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/SECURITY.md)
- [.github/workflows/ci.yml](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/.github/workflows/ci.yml)
- [package.json](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/package.json)

[Wiki 홈](Home)
