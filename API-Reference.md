# API 안내

이 페이지는 주요 경로의 지도입니다. 정확한 query/body/응답 및 권한 제한은 해당 커밋의 route와 `src/api/auth.js`를 기준으로 합니다. 모든 `/api` 경로가 모든 토큰에 허용되는 것은 아닙니다.

## 인증과 준비 상태

| Method | 경로 | 용도 |
|---|---|---|
| GET | `/health` | 생존 |
| GET | `/ready` | readiness 응답 |
| GET | `/service-ready` | 서비스 준비 상세 |
| GET | `/trading-ready` | 거래 준비 상세 |
| GET | `/api/auth/status` | 인증 요구 확인 |
| POST | `/api/auth/login` | `{ "token": "..." }` 검증 |

인증 API 요청에는 `Authorization: Bearer <token>`을 보냅니다. 실제 토큰을 URL, 공개 문서, 스크린샷이나 로그에 넣지 않습니다.

```bash
curl -fsS http://127.0.0.1:3000/api/status   -H "Authorization: Bearer ${COINPILOT_API_TOKEN}"
```

`COINPILOT_API_TOKEN`은 이 예제의 shell 변수이며 서버 `.env` 키가 아닙니다.

## 주요 조회

| 영역 | GET 경로 |
|---|---|
| 계좌·포지션 | `/api/status`, `/api/account`, `/api/positions`, `/api/statistics` |
| 거래·손익 | `/api/trades`, `/api/cumulative-pnl`, `/api/today-summary` |
| 자산 이력 | `/api/portfolio/history`, `/api/portfolio-analysis` |
| 공개 시장 | `/api/target-coins`, `/api/market/prices`, `/api/market/prices/snapshot`, `/api/market/candles/:coin` |
| 전략 분석 | `/api/coin-analysis`, `/api/all-coin-scores`, `/api/trading-recommendations` |
| 설정 | `/api/investment-config`, `/api/parameter-ranges`, `/api/investment-presets` |
| 검증 | `/api/paper-validation`, `/api/paper-validation/summary`, `/api/scalping-validation`, `/api/strategy-readiness` |
| 연구 | `/api/momentum-shadow`, `/api/strategy-research`, `/api/live-execution-evidence` |
| 진단 | `/api/system-status`, `/api/logs` |
| 알림·자동매매 | `/api/notifications/status`, `/api/automation/history` |

paper summary는 모바일용 축약 응답입니다. 전체 원장과 같은 상세 거래 배열이 있다고 가정하지 않습니다. route별 `limit`, `period`, market query는 허용 범위를 확인합니다.

## 주요 변경

| POST 경로 | 동작 |
|---|---|
| `/api/control/start`, `/api/control/stop` | 자동매매 시작·중지 |
| `/api/config/update`, `/api/investment-config/update` | 설정 변경 |
| `/api/investment-presets/apply` | 투자 preset 적용 |
| `/api/paper-validation/start`, `/api/paper-validation/stop` | paper 세션 제어 |
| `/api/virtual/deposit`, `/api/virtual/withdraw`, `/api/virtual/reset` | 가상 지갑 변경 |
| `/api/trade/buy`, `/api/trade/sell`, `/api/trade/quick` | 수동 주문 |
| `/api/trade/execute`, `/api/trade/execute-bundle` | 주문/묶음 실행 |
| `/api/trade/smart-buy`, `/api/trade/smart-sell` | smart 주문 |
| `/api/live/credentials` | HTTPS LIVE 키 등록 |
| `/api/notifications/register`, `/api/notifications/unregister` | 알림 장치 등록 관리 |

실거래 변경 예제는 실행하지 않고 route 계약을 먼저 읽습니다. 수동 주문은 `Idempotency-Key`를 요구하며, payload의 금액·market·거래 모드를 서버에서 검사합니다. 읽기 전용 paper observer는 주문·세션 start/stop을 차단합니다.

## 실시간·AI

`GET /api/stream`은 인증된 SSE 채널입니다. 웹은 Socket.IO도 사용하며, iOS는 SSE 이벤트를 받아 refresh를 합칩니다. 재접속 후에는 API snapshot을 다시 읽어 상태를 맞춥니다.

AI 경로는 `/api/ai/providers`, `/api/ai/monitoring`, `/api/ai/events`, `/api/ai/consultations`, `/api/ai/effectiveness`, `/api/ai/sessions` 및 consult/session 제어로 구성됩니다. 자문 출력은 주문 승인이나 수익 보장이 아닙니다.

## 확인한 소스

- [src/api/dashboardServer.js](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/src/api/dashboardServer.js)
- [src/api/auth.js](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/src/api/auth.js)
- [src/api/routes/trading.js](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/src/api/routes/trading.js)
- [src/api/routes/config.js](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/src/api/routes/config.js)
- [src/api/routes/portfolio.js](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/src/api/routes/portfolio.js)

[Wiki 홈](Home)
