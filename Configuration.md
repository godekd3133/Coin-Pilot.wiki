# 환경 설정

환경 설정의 기준은 `.env.example`, `src/config/envSchema.js`, `src/config/runtimeConfig.js`입니다. 스키마는 키와 타입을 검증하며 실제 기본값은 runtime 조립 코드나 각 CLI에서 결정됩니다. 잘못된 타입을 임의 기본값으로 처리한다고 가정하지 않습니다.

## 주요 설정

| 설정 | 용도 |
|---|---|
| `DRY_RUN` | `true`는 가상 거래, `false`는 실거래 경로 |
| `TRADING_STRATEGY` | 기본 `oversold_reaction_scalping` |
| `TARGET_COINS` | `KRW-BTC,KRW-ETH` 등 명시 목록 또는 `ALL` |
| `SCALP_MAX_MARKETS` | `ALL`일 때 거래대금 상위 스캔 규모 |
| `DASHBOARD_PORT` | 웹 포트, 예시 기본 3000; `PORT`는 사용하지 않음 |
| `DASHBOARD_HOST` | 바인딩 주소; 개발은 `127.0.0.1` 권장 |
| `DASHBOARD_START_TRADER_ON_BOOT` | boot 자동 시작 여부; 기본 true |
| `SCALP_REQUIRE_VALIDATION_PASS` | LIVE 시작의 성과 리포트 검사; 기본 true |
| `SCALP_RISK_CHECK_INTERVAL_MS` | 포지션 보호 확인 간격 |
| `SCALP_MAX_RISK_DATA_GAP_SECONDS` | 리스크 데이터 공백 한도 |
| `SCALP_MAX_ANALYSIS_DATA_GAP_SECONDS` | 분석 대상 누락 공백 한도 |
| `SCALP_MAX_CANDLE_AGE_SECONDS` | 진입 캔들 freshness; 0이면 단위별 계산 |

`ALL`은 매초 모든 마켓을 조회한다는 의미가 아닙니다. 시작 시 유동성 상위 마켓을 선택합니다. 분석 신호 설정은 `SCALP_RSI_*`, 반등·거래량·종가강도·추세 필터 및 지연 확인 설정으로 구성됩니다. 세부 수치와 단위는 해당 버전 `.env.example`에서 확인하세요.

## dashboard 인증

| 토큰 | 권한 |
|---|---|
| `DASHBOARD_TOKEN` | 전체 운영자 권한 |
| `DASHBOARD_MOBILE_TOKEN` | 네이티브 앱용 명시된 조회·변경 allowlist |
| `DASHBOARD_READ_ONLY_TOKEN` | 제한된 조회 경로와 파라미터만 허용 |

토큰은 서로 다른 충분히 긴 랜덤 값을 사용합니다. 전체 토큰과 mobile 토큰을 읽기 전용으로 취급하지 않습니다. 인증 없는 외부 바인딩은 기본적으로 거부되고 loopback만 허용됩니다. 토큰이 설정되면 기본 바인딩이 달라질 수 있으므로 개발에서는 host를 명시합니다. 외부 서비스는 HTTPS와 인증을 함께 설정합니다.

## 원장과 프로필 분리

| 설정 | 저장 데이터 |
|---|---|
| `DRY_PORTFOLIO_FILE` | 포트폴리오 상태; LIVE 관련 파생 파일의 기준 경로로도 사용 |
| `PAPER_VALIDATION_FILE` | paper 세션 원장 |
| `PORTFOLIO_HISTORY_FILE` | 자산 이력 |
| `SCALP_VALIDATION_OUTPUT_FILE` | 스캘핑 검증 리포트 |
| `COINPILOT_STATE_DIR` | 최적화 등 상태 저장소의 기준 |
| `LIVE_EXECUTION_EVIDENCE_FILE` | LIVE 실행 증거 |
| `AUTO_RECOVERY_STATE_FILE` | 운영자 자동매매 start/stop intent 경로 재정의 |

```bash
npm run inspect:runtime-storage-plan
```

저장소 계획 명령으로 실제 경로를 확인합니다. `COINPILOT_STATE_DIR` 하나가 모든 원장을 일괄 재배치한다고 가정하지 말고 개별 경로도 확인하세요. 프로필마다 writer와 상태 파일을 분리합니다.

## LIVE 키 등록 프로필

`DASHBOARD_LIVE_CREDENTIAL_SETUP_MODE=true`는 LIVE, 인증, HTTPS 및 수동 준비 프로필을 위한 설정입니다. `DASHBOARD_LIVE_MANUAL_PREPARE_ON_BOOT=true`, `DASHBOARD_START_TRADER_ON_BOOT=false`가 필요합니다. 등록한 Upbit 키는 서버에서 암호화 저장하고 앱에 기존 값을 반환하지 않습니다. 암호화 파일과 key 파일은 원장과 별도로 접근을 제한합니다.

자동 복구와 검증 갱신 옵션은 [운영](Operations)에 설명합니다. 이 문서의 설정 설명은 운영 서버에 실제 적용된 값의 증거가 아닙니다.

## 확인한 소스

- [.env.example](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/.env.example)
- [src/config/envSchema.js](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/src/config/envSchema.js)
- [src/config/runtimeConfig.js](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/src/config/runtimeConfig.js)
- [src/runtime/profileStoragePlan.js](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/src/runtime/profileStoragePlan.js)
- [src/api/auth.js](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/src/api/auth.js)

[Wiki 홈](Home)
