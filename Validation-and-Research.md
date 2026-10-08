# 검증과 연구

검증은 질문을 구분해서 수행합니다. 좋은 historical 수치, 실제 설정의 paper 성과, LIVE 정산 증거는 서로 다른 자료입니다.

## 명령 지도

| 명령 | 확인하는 것 |
|---|---|
| `npm run validate:scalping` | tuned holdout 후보 탐색 |
| `npm run validate:scalping:fixed` | 현재 runtime 설정을 고정한 검증 |
| `npm run validate:scalping:segments` | 시간 구간별 성과 진단 |
| `npm run validate:scalping:portfolio` | 공유 현금·포지션 제한 포함 진단 |
| `npm run validate:scalping:no-trade-fill` | 무체결 candle flat-fill 연구 |
| `npm run validate:shadow` | relaxed shadow holdout 진단 |
| `npm run compare:scalping` | 같은 candle window의 후보 비교 |
| `npm run paper:smoke` | DRY_RUN smoke |
| `npm run paper:forward` | forward paper 관찰 |
| `npm run research:momentum-shadow:status` | 별도 shadow owner 상태 |
| `npm run research:momentum-shadow:preflight` | 추가 후보의 read-only 준비 확인 |
| `npm run verify:live-settlement` | 기본 read-only 정산 진단; 명시된 실거래 옵션은 별도 |

portfolio, shadow, no-trade-fill 및 momentum 연구 결과를 LIVE 승격 리포트로 대체하지 않습니다. 연구 output 경로를 분리해 기본 `scalping_validation.json`을 덮어쓰지 않습니다. smoke/forward 명령은 paper 상태를 기록하는 실행이고 단순 조회 명령은 아닙니다.

## 재현 가능한 비교

검증을 비교할 때 다음을 함께 보존합니다.

- source revision과 전략/market 목록
- complete config snapshot과 세션 ID
- raw candle window, candle 단위, 데이터 무결성 결과
- 수수료·슬리피지·진입 실행 모델
- training/holdout 경계와 표본 수
- 보고서 생성 시각·모드와 각 출력 파일

`SCALP_VALIDATION_CANDLES_FILE`을 지정하면 cache에서 모든 선택 market이 있어야 하며 누락 market을 현재 네트워크로 보충하지 않습니다. `SCALP_VALIDATION_CONFIG_SNAPSHOT_FILE`로 complete paper 설정을 재사용할 수 있습니다. 캔들 단위 불일치나 불완전 snapshot은 실패로 처리합니다.

Upbit raw candle 간격의 빈 구간은 무체결로 인한 생략일 수 있습니다. 연구용 synthetic fill은 표시를 유지하고 raw LIVE gate 증거와 분리합니다. 후보 grid를 제한한 결과도 전체 grid 검증과 동일하게 취급하지 않습니다.

## paper telemetry 해석

Signal funnel은 어느 필터에서 후보가 줄어드는지 설명합니다. 고유 signal window 집계는 같은 1분봉을 반복 관측한 수치와 구분합니다. entry confirmation 성공/취소, stale candle, candle 부족, 분석 연속성은 거래 수익과 별도입니다.

strict·shadow·looseShadow 장부와 다른 설정 세션의 손익을 무조건 합치지 않습니다. 비교 가능한 cohort 여부를 확인합니다. quote 기반 비용 민감도는 실제 체결 비용이 아닙니다. 최소 표본·confidence·관찰 기간 조건이 충족되지 않으면 수익성을 확정하지 않습니다.

## 검증 범위

이 Wiki 작성 중 거래 프로세스, 검증 CLI, 배포 또는 실주문을 실행하지 않았습니다. 문서와 source의 계약을 확인했습니다. 현재 운영 상태, 기기 QA, 장기 수익성은 별도 실행 증거로 판단해야 합니다.

## 확인한 소스

- [package.json](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/package.json)
- [src/scripts/validateScalping.js](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/src/scripts/validateScalping.js)
- [src/scripts/verifyLiveSettlement.js](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/src/scripts/verifyLiveSettlement.js)
- [README.md](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/README.md)

[Wiki 홈](Home)
