# 운영과 장애 대응

이 문서는 저장소의 운영 계약을 설명합니다. 서버 현재 상태나 최신 배포 완료 여부를 입증하지 않습니다. 과거 audit나 `ops/lightsail/live-profile.md`의 시점별 결과는 해당 날짜의 기록입니다.

## 프로필 배치

paper와 LIVE는 포트, 원장, 인증 토큰, 프로필 writer를 분리합니다. LIVE systemd 예시는 loopback 서비스와 Nginx `/live/` reverse proxy를 사용합니다. 배포할 때는 소스 revision, Node runtime, env, persistent data 경로를 함께 기록합니다.

| 파일 | 역할 |
|---|---|
| `ops/systemd/coinpilot-live.service` | LIVE 프로세스·종료 계약 |
| `ops/systemd/coinpilot-live.env.example` | LIVE 설정 예시 |
| `ops/systemd/coinpilot-upbit-rate.service` | 같은 호스트 공개 API quota coordinator |
| `ops/nginx/coinpilot-live-location.conf` | LIVE reverse proxy 예시 |
| `ops/lightsail/verify-live-host.sh` | 운영 호스트 확인 도구 |
| `ops/launchd/` | macOS 연구 shadow 유지 예시 |

## 읽기 중심 확인

실제 설치된 unit 이름·주소에 맞춰 실행합니다.

```bash
systemctl status coinpilot-live coinpilot-upbit-rate --no-pager
journalctl -u coinpilot-live -n 100 --no-pager
curl -fsS http://127.0.0.1:3101/health
curl -fsS http://127.0.0.1:3101/service-ready
```

인증된 `/api/status`, `/api/positions`, `/api/strategy-readiness`로 거래 모드, 포지션, 잠금 사유를 추가 확인합니다. 원시 journal과 audit JSON에는 개인 계좌 정보가 있을 수 있으므로 공개 문서에 붙이지 않습니다.

## 재시작과 종료

LIVE unit의 `TimeoutStopSec=infinity`는 열린 포지션의 protective drain을 위한 계약입니다. `systemctl stop/restart`가 포지션 정리 또는 거래소 상태 검증을 기다릴 수 있습니다. 서비스를 강제 종료하거나 writer lock을 수동 삭제하기 전에 포지션과 보호 소유자를 확인합니다.

원장과 journal은 소스 교체와 함께 지우지 않습니다. 백업은 관련 상태·주문 증거·암호화 키를 일관된 시점으로 보존하고, 복원 후 계좌 정합성을 확인합니다. 다른 writer가 살아 있는 프로필을 복원·동시 실행하지 않습니다.

## 자동 복구와 boot intent

복구 supervisor는 일부 데이터 공백·거래소 확인 실패에서 healthy probe 조건을 충족하면 `trader.start()`를 재호출합니다. 현재 start 검사를 다시 통과해야 합니다. 명시적인 운영자 stop은 자동 재개 대상으로 취급하지 않으며 start/stop intent는 프로필에 지속 저장됩니다. boot 자동 시작 옵션뿐 아니라 저장된 intent도 확인합니다.

LIVE fixed validation refresher는 정기 또는 시작 실패 후 리포트를 갱신할 수 있습니다. 갱신이 성공해도 검증 결과가 실패이면, 성과 gate를 사용하는 프로필에서는 시작이 계속 차단됩니다.

## 장애별 확인 순서

| 증상 | 먼저 확인할 것 |
|---|---|
| LIVE 시작 실패 | readiness의 사유, fixed report 계약, 계좌·위험 감시 상태 |
| `SYNC_REQUIRED` | 관리 market 계좌·미체결 주문과 reconciliation |
| `risk_data_gap` / `analysis_data_gap` | 네트워크, coordinator, ticker/candle freshness, 누락 market |
| 주문 `unknown` | journal identifier, 거래소 주문 조회, 정산 증거; 재주문 전 해결 |
| writer lock 실패 | 기존 프로세스와 실제 프로필 경로; 중복 writer 여부 |
| 키 등록 거부 | HTTPS, matching LIVE 모드, 인증, 허용 IP, 수동 준비 설정 |
| iOS 모드 불일치 | paper/LIVE 각각의 주소와 서버가 보고한 mode |
| 종료 지연 | 열린 포지션, protective drain, 거래소 조회 가능 상태 |

성과 gate 관련 오류를 해결할 때는 [현재 gate 동작](Trading-and-Safety)을 읽습니다. 오래된 문서의 “항상 성과 검증이 강제된다”는 설명을 현재 옵션 계약보다 우선하지 않습니다.

## 확인한 소스

- [ops/systemd/coinpilot-live.service](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/ops/systemd/coinpilot-live.service)
- [ops/systemd/coinpilot-live.env.example](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/ops/systemd/coinpilot-live.env.example)
- [src/runtime/autoRecoverySupervisor.js](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/src/runtime/autoRecoverySupervisor.js)
- [src/runtime/liveValidationReportRefresher.js](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/src/runtime/liveValidationReportRefresher.js)

[Wiki 홈](Home)
