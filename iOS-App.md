# iOS 앱

현재 iOS target은 SwiftUI 네이티브 앱입니다. 홈·주문·자산·마켓·더보기 탭을 사용하고 웹 dashboard HTML을 앱 화면으로 묶지 않습니다. `mobile/web`의 연결 shell과 예전 WebView 화면을 현재 target과 혼동하지 않습니다.

## 데이터 모드

| 모드 | 데이터 | 의미 |
|---|---|---|
| `server` | 연결한 paper/LIVE 서버 | 실제 서버 상태 조회·제어 |
| `bundled-preview` | 가상 샘플 | UI 예시·미리보기 |
| `bundled-local` | 빌드 시 명시한 공개 시장 데이터 | 로컬 시장 데이터·replay |

preview 화면이나 offline replay 결과는 LIVE 계좌/체결 증거가 아닙니다. server 앱은 서버가 보고한 거래 모드를 검증한 뒤 계좌·거래 정보를 읽습니다. paper workspace에 LIVE 서버를 조용히 붙이지 않습니다.

## 로컬 빌드

저장소 루트에서 실행합니다. Xcode와 해당 SDK가 필요합니다.

```bash
npm --prefix mobile run ios:open
npm --prefix mobile run ios:build:sim
npm --prefix mobile run ios:build:preview
```

일반 simulator build는 server 모드, preview 명령은 bundled-preview 모드입니다. macOS target 명령과 로컬 시장 데이터 pack 절차는 `mobile/README.md`를 참고합니다. TestFlight 업로드는 `mobile/scripts/testflight-upload.sh`를 사용하지만 서명·계정·업로드 권한과 배포 검증은 별도입니다.

## 서버 연결과 키

앱에서 paper와 LIVE 주소를 각각 설정합니다. 해당 서버의 mobile 토큰 또는 전체 운영자 토큰을 사용하며, 토큰은 서버별로 device Keychain에 저장합니다. LIVE 키 등록은 일치하는 HTTPS LIVE 서버에 전달하고 입력을 비웁니다. 거래소 키는 서버에 암호화 저장되고 기존 키 값을 앱이 조회하지 않습니다.

Upbit 키에는 계좌 조회와 필요한 주문 권한을 사용하고 출금 권한은 제외합니다. 허용 IP에는 실제 서버의 송신 IP를 등록합니다. 앱 자체가 거래 worker를 수행하는 구조가 아니므로 앱을 닫아도 서버 상태를 별도로 확인합니다.

## 상태 해석과 QA

`SYNC_REQUIRED`는 관리 대상 계좌·미체결 주문 정합성 확인이 필요하다는 뜻입니다. `PROTECTIVE_ONLY`는 신규 진입을 멈추고 기존 관리 포지션 보호를 이어가는 상태입니다. 결측 값과 stale 데이터를 실제 0잔고로 표시하지 않습니다.

CI는 server 모드와 preview 모드를 각각 simulator 빌드하고 preview resource 포함 여부를 검사합니다. 실제 기기, background 복귀, 네트워크 전환, push 수신, TestFlight 동작은 기기에서 별도로 확인해야 합니다.

## 확인한 소스

- [mobile/README.md](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/mobile/README.md)
- [mobile/package.json](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/mobile/package.json)
- [.github/workflows/ci.yml](https://github.com/godekd3133/Coin-Pilot/blob/ef0fa6bd96222be61dbe512f98221d42e695b264/.github/workflows/ci.yml)

[Wiki 홈](Home)
