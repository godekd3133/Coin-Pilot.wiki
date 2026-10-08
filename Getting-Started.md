# 빠른 시작

## 준비

Node.js는 `.nvmrc`의 24.21.0을 개발 기준으로 사용합니다. 지원 범위는 24.21.0 이상 24.x 패치 버전이며 다른 major는 실행 전 검사에서 거부됩니다. iOS 빌드와 전체 `npm test`에는 macOS의 Xcode/Swift 도구도 필요합니다.

```bash
git clone https://github.com/godekd3133/Coin-Pilot.git
cd Coin-Pilot
nvm install
nvm use
npm ci
cp .env.example .env
```

`.env`에는 개인 키와 토큰을 넣을 수 있으므로 Git에 올리지 않습니다. 처음 paper를 실행할 때는 Upbit private 키가 필요하지 않습니다.

## 첫 실행: 격리 staging

```bash
DASHBOARD_HOST=127.0.0.1 DASHBOARD_START_TRADER_ON_BOOT=false npm run dashboard:staging
```

기본 주소는 `http://127.0.0.1:3100`입니다. staging runner는 실제 `src/index.js`를 실행하며 `DRY_RUN=true`, 빈 Upbit 키, BTC/ETH 대상, 별도 `.staging-runtime/<실행 시각>/` 저장소를 설정합니다. 자동 진입을 시험할 때는 이 격리 세션의 제어 버튼으로 시작합니다. 공개 시장 데이터 조회에는 네트워크가 필요합니다.

기존 `.env`의 TLS·인증·LIVE 전용 준비 설정도 일부 상속됩니다. 처음 사용하는 개발 환경의 paper 설정으로 실행하고, LIVE 전용 설정이 있다면 별도 개발 checkout에서 준비하세요. 인증을 설정했다면 웹에서 해당 dashboard 토큰으로 로그인합니다.

## 실행 명령 선택

| 목적 | 명령 | 의미 |
|---|---|---|
| 실제 trader + 웹 | `npm start` | `.env` 모드와 저장소 사용, 기본 boot 자동 시작 |
| 코드 변경 시 재실행 | `npm run dev` | Node watch로 기본 entrypoint 실행 |
| 샘플 dashboard | `npm run dashboard` | mock trader 기반 UI; 실제 계좌 증거 아님 |
| 기존 paper 원장 조회 | `npm run dashboard:paper -- /path/to/paper_validation.json` | 읽기 전용, 주문·세션 제어 차단 |
| 격리 paper 환경 | `npm run dashboard:staging` | 별도 저장소의 실제 DRY_RUN trader |

일반 실행 전에 `DRY_RUN`, 자동 시작 설정, 저장소 경로를 확인합니다. paper와 LIVE 프로세스가 같은 원장을 쓰지 않게 합니다.

## 정상 시작 확인

`/health`는 프로세스 생존, `/service-ready`는 서비스 준비, `/trading-ready`는 거래 준비를 확인하는 별도 경로입니다. HTTP 생존 응답만으로 키 등록이나 주문 가능 상태를 판단하지 않습니다.

```bash
curl -fsS http://127.0.0.1:3100/health
curl -fsS http://127.0.0.1:3100/service-ready
```

인증, 저장소, 실제 주문 흐름은 [환경 설정](Configuration), [매매와 보호 동작](Trading-and-Safety)을 이어서 읽으세요.

## 확인한 소스

- [package.json](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/package.json)
- [.nvmrc](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/.nvmrc)
- [src/scripts/runStagingDashboard.js](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/src/scripts/runStagingDashboard.js)
- [src/scripts/runPaperDashboard.js](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/src/scripts/runPaperDashboard.js)

[Wiki 홈](Home)
