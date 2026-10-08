# 매매와 보호 동작

## 기본 자동 진입

1. 완료된 캔들에서 과매도와 반등 조건을 계산합니다.
2. RSI 회복, 양봉, 거래량, 종가강도, 추세 등 설정된 필터를 확인합니다.
3. 신호 확인 후 설정된 지연을 기다립니다.
4. ticker와 캔들을 다시 조회해 freshness, 신호 유지, 추격·되밀림 한도를 확인합니다.
5. 계좌, 투자 한도, 포지션 제한, 중복 주문 경계 등을 통과한 경우 주문합니다.
6. 관측된 체결과 정산을 확인해 포지션·실행 증거에 반영합니다.

초기 분석 통과와 지연 재검증 성공은 다른 단계입니다. 신호 후보 수를 실제 체결 수로 해석하지 않습니다.

## LIVE 시작 검사

`DRY_RUN=false`는 실제 주문 경로를 선택합니다. 자동매매 start는 별도의 위험 감시·계좌 동기화·시작 조건을 확인합니다.

`SCALP_REQUIRE_VALIDATION_PASS`의 기본값은 true입니다. 이 경우 `fixed_config` 리포트, 유효 기간, 현재 전략/마켓/설정 일치, 승격·신뢰도 조건 등을 검사합니다. tuned grid 결과를 같은 리포트로 사용할 수 없습니다. `npm run validate:scalping:fixed`로 현재 설정의 검증을 생성합니다.

현재 코드에는 운영자가 이 값을 false로 설정하여 **성과 리포트 검사만 선택적으로 제외**하는 경로가 있습니다. 이 선택이 계좌 정합성, 주문 보호, 리스크 감시 또는 수익성 검증 완료를 뜻하지 않습니다. LIVE의 리스크 확인 간격과 데이터 공백 감지는 계속 필수입니다.

## 포지션 보호와 중지

손절·익절·최대 보유시간 등의 보호는 서버가 관측한 가격을 기준으로 실행됩니다. Upbit에 거래소 자체 stop 주문을 맡기는 구조로 가정하지 않습니다. 서버 생존과 시장 데이터 연속성이 보호에 직접 영향을 줍니다.

리스크 데이터 공백, 분석 공백, 거래소 상태 불명확 등의 상황에서는 신규 진입을 차단하거나 중지합니다. 열린 LIVE 포지션이 있으면 `PROTECTIVE_ONLY`에서 보호 감시가 지속될 수 있습니다. 제어 화면의 중지와 포지션이 모두 정리된 종료는 다른 상태입니다.

수동 LIVE 준비는 자동 신호 진입을 켜지 않고 계좌·미체결 주문을 확인합니다. `DASHBOARD_LIVE_MANUAL_RISK_PROTECTION=true`이면 수동으로 체결한 관리 대상 포지션에도 서버 보호 감시를 적용할 수 있습니다.

## 주문 멱등성과 불확실한 결과

수동 주문 API는 `Idempotency-Key`를 요구합니다. 같은 의도의 재시도에는 같은 키를 사용하고, 새 주문 의도에는 새 키를 사용합니다. 서버는 exchange POST 전에 intent와 identifier를 journal에 남깁니다. 응답이 유실된 재시도는 identifier 조회로 해결하며 같은 의도를 다시 POST하지 않습니다.

묶음·smart 주문은 leg별 identifier를 보존합니다. 체결 결과가 확정되지 않은 `unknown` 상태에서 새 키로 동일 주문을 다시 넣으면 중복 주문이 될 수 있습니다. 주문·계좌 조회와 원장 증거로 상태를 먼저 확인합니다.

## 손익을 읽는 기준

백테스트의 수수료·슬리피지는 모델 값이고, paper 거래는 가상 실행입니다. LIVE 실행 증거에서 주문·체결·지갑 정산을 구분합니다. shadow/looseShadow는 진단 원장이며 strict 원장과 섞어 성과로 표시하지 않습니다. 결측·stale·표본 부족은 0원 수익과 다릅니다.

## 확인한 소스

- [src/trader/tradingLifecycle.js](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/src/trader/tradingLifecycle.js)
- [src/api/manualOrderIdempotencyStore.js](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/src/api/manualOrderIdempotencyStore.js)
- [src/runtime/exitHandlers.js](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/src/runtime/exitHandlers.js)

[Wiki 홈](Home)
