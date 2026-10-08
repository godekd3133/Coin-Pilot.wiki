# 시스템 구조

CoinPilot은 서버가 거래·계좌·원장을 관리하고, 웹과 iOS가 서버 API를 통해 상태를 조회하고 제어하는 구조입니다.

```text
웹 public/ ───────┐
                 ├─ HTTP API / SSE / Socket.IO ─ DashboardServer
SwiftUI iOS ─────┘                                  │
                                      MultiCoinTrader + 주문 서비스
                                                   │
                              신호 분석 / 리스크 감시 / 거래소 정합성
                                                   │
                          거래소 adapter ─ Upbit / 선택적 Binance
                                                   │
                           JSON 원장 / 주문 journal / 실행 증거
```

## 코드 지도

| 경로 | 책임 |
|---|---|
| `src/index.js` | 환경 검증, 프로필 소유권 확보, trader/server 생성, 종료·복구 연결 |
| `src/config/` | 환경 스키마, typed 접근자, runtime 설정·거래 한도 |
| `src/trader/` | 거래 lifecycle, 포지션·주문·계좌 동기화 |
| `src/strategy/`, `src/analysis/` | 스캘핑·레거시·모멘텀 전략과 지표 |
| `src/risk/` | 가격/분석 데이터 공백, 캔들 freshness, 손실 제한 |
| `src/api/`, `src/api/routes/` | 인증, API, 주문 멱등성, push·실시간 전송 |
| `src/exchange/` | 거래소 선택 및 Binance adapter |
| `src/runtime/` | writer lock, 저장소, 종료 처리, 자동 복구 |
| `src/backtest/`, `src/research/`, `src/scripts/` | 백테스트·검증·연구 CLI |
| `public/` | 웹 대시보드와 PWA |
| `mobile/ios/App/App/` | 네이티브 SwiftUI 앱 |
| `test/`, `mobile/tests/` | Node 및 Swift 검증 |
| `ops/` | systemd, Nginx, Lightsail, macOS 연구 launchd 예시 |

## 시작과 저장소 소유권

환경을 읽고 지원 Node 버전과 설정을 검증한 다음, 프로필 writer lock을 얻어 원장을 로드합니다. dashboard 준비 후 종료 handler와 복구 supervisor를 연결하고 boot intent에 따라 자동매매를 시작합니다. LIVE 키 등록 프로필은 키가 없어도 UI를 열 수 있지만 키 검증·계좌 정합성 확인 전 주문은 잠겨 있습니다.

동일 프로필에는 하나의 writer만 사용합니다. 읽기 전용 paper dashboard는 별도 관찰자입니다. 재시작과 배포에서도 원장 경로를 유지해야 하며, 코드 배포 디렉터리와 지속 데이터 디렉터리를 분리합니다.

## 시장 데이터와 연구 경계

공개 시장 데이터 클라이언트와 계좌/주문 클라이언트가 분리됩니다. 프로세스 내 요청 큐는 리스크 확인에 우선권을 주며, 같은 IP의 여러 프로세스는 별도 rate coordinator로 공개 quota를 공유할 수 있습니다. private 계정 요청까지 host-wide 조정한다고 가정하지 않습니다.

기본 스캘핑 모드에서는 레거시 종합점수용 백테스트·유전 최적화 루프를 시작하지 않습니다. momentum shadow와 AI 자문은 별도 연구·관찰 기능이며 결과 자체가 LIVE 주문 승인을 뜻하지 않습니다.

## 확인한 소스

- [src/index.js](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/src/index.js)
- [src/runtime/profileWriterStartup.js](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/src/runtime/profileWriterStartup.js)
- [src/api/dashboardServer.js](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/src/api/dashboardServer.js)

[Wiki 홈](Home)
