Release Note
============

## Change Log
### 5.6.0 (2026-11-20)
- 오퍼월 V2 > 적응형 가로모드 지원
  - 어드민 화면 방향 설정에 따라 적응형 가로/세로모드 적용
- 오퍼월 V2 > placement 파라미터를 받는 `show`·`showDetail` 함수 추가 ([Link](https://github.com/adiscope/Adiscope-Android-Sample#show-with-placement))
  - 영문 대소문자·숫자 외 문자가 있으면 `INVALID_REQUEST`로 show 실패
- 오퍼월 V2 마이너 버그 수정
- RV/Inter/RI > 네트워크사의 닫힘 콜백이 일정 시간 오지 않으면 노출 상태를 초기화하도록 개선 (RV·RI 3분, Inter 1분)
- 애디스콥 모듈 컨슈머 프로가드 규칙 정리
  - `adiscopeCore`의 gms 유지 범위 축소, 네트워크 어댑터 규칙 최신화, DEX 최적화 (R 클래스 정리)
- 네트워크 SDK 업데이트
  - vungle: 7.7.3 → `7.7.8`
  - inmobi: 11.2.0 → `11.5.0`
  - ironsource: 9.4.0 → `9.6.0`
  - dt exchange: 8.4.4 → `8.4.7`
  - pubmatic: 4.11.0 → `5.4.1`

<br/>

### 5.5.0 (2026-09-15)
- 이니셜라이즈 동작 개선
  - 이니셜라이즈 전 getInstance() 호출 시 `null`을 반환하던 동작 개선
    - 광고 객체는 이니셜라이즈 여부와 관계없이 싱글톤으로 반환
    - 신규 에러코드 `NOT_INITIALIZED`(14) 추가 ([Link](https://github.com/adiscope/Adiscope-Android-Sample/blob/master/docs/error_info.md))
    - 이니셜라이즈 전 load/show 호출 시 fail 콜백 전달 (RV/Inter/RI/Offerwall 공통 적용)
  - 이니셜라이즈 진행 중 중복 호출 시 마지막에 설정한 activity·listener로 교체 후 콜백 1회만 전달
- 오퍼월 V2 버그 수정 및 개선
  - configuration 변경(멀티윈도우·다크모드·언어·글꼴 크기 변경 등)에 의한 액티비티 재생성 케이스의 동작 개선
    - 메인화면에서 configuration 변경 발생하면 `onOfferwallAdClosed` 콜백이 잘못 전달되던 문제 수정
    - 상세화면 랜딩페이지 재이동·팝업 재노출 문제 수정
  - 탑캐러셀 확장형 타입 개선
    - 대형기기·멀티윈도우 환경에서 특정 케이스에 레이아웃 깨짐이 발생하는 현상 수정
    - 터치/스크롤 영역을 전체 영역으로 확대
- 네트워크 SDK 업데이트
  - pangle: 7.9.1.3 → 8.1.0.5
  - chartboost: 9.11.0 → 9.14.0
- 버그 수정

<br/>

### 5.4.3 (2026-07-30)
- 오퍼월 V2 > 탑캐러셀 확장형 타입 관련 크래시 수정
  - 이미지 처리 방식 개선
  - targetSdk 36 세로모드 고정 설정값 추가 (`PROPERTY_COMPAT_ALLOW_RESTRICTED_RESIZABILITY="true"`)

<br/>

### 5.4.0 (2026-06-24)
- RI 신규 인터페이스 추가 (`load`, `isLoaded`, `showWithPopup`) ([Link](https://github.com/adiscope/Adiscope-Android-Sample#rewarded-interstitial-ads))
  - 기존 `show()`에서 인트로스크린 제거, 팝업 노출 기능은 `showWithPopup()`으로 분리
  - show fail 혹은 광고 시청 후 내부적으로 같은 유닛을 재로드하는 기능 제거
- 신규 에러코드 `INSUFFICIENT_MEMORY`(13) 추가 ([Link](https://github.com/adiscope/Adiscope-Android-Sample/blob/master/docs/error_info.md))
- 빌드 환경 최신화
  - AGP: 8.6.1 → 8.11.1
  - Gradle: 8.7 → 8.13
  - Kotlin: 2.0.0 → 2.2.21
  - targetSdk: 35 → 36
  - JDK: 1.8 → 17
- 네트워크 SDK 업데이트
  - admob: 24.8.0 → `25.2.0`
  - applovin: 13.5.1 → `13.6.2`
  - pangle: 7.8.5.2 → `7.9.1.3`
  - vungle: 7.6.3 → `7.7.3`
  - tnkpub: 7.25.03 → `7.25.05`
  - mobvista: 17.0.61 → `17.1.51`
  - inmobi: 11.1.0 → `11.2.0`
  - verve: 3.7.1 → `3.8.1`
  - bidmachine: 3.5.1 → `3.6.1`
  - dt exchange: 8.4.2 → `8.4.4`
  - ogury: 6.2.1 → `6.2.2`
  - moloco: 4.5.0 → `4.8.0`
  - ironsource: 9.2.0 → `9.4.0.0`
  - bigo: 5.6.2 → `5.8.2`
  - line: 2.9.20251028 → `3000.0.1`
- MAX smaato, aps 비더 제거
- 마이너 버그 수정

<br/>

### 5.3.2 (2026-07-30)
- 오퍼월 V2 > 탑캐러셀 확장형 타입 관련 크래시 수정
  - 이미지 처리 방식 개선
  - targetSdk 36 세로모드 고정 설정값 추가 (`PROPERTY_COMPAT_ALLOW_RESTRICTED_RESIZABILITY="true"`)

<br/>

### 5.3.0 (2026-04-16)
- 오퍼월 V2 > 탑캐러셀 확장형 타입 추가
- setUserIdChild() 신규 인터페이스 함수 추가 ([Link](https://github.com/adiscope/Adiscope-Android-Sample?tab=readme-ov-file#3-set-user-info))
- MAX moloco, unityads SDK 업데이트
    - moloco: 4.4.0 → `4.5.0`
    - unityads: 4.16.5 → `4.16.6`

<br/>

### 5.2.0 (2026-02-23)
- MAX Creative Debugger 비활성화
- admob dynamic bid 제거
- MAX 비더 추가 (verve)
  - verve: `3.7.1`
- 네트워크 SDK 버전 업데이트
  - admob: 24.4.0 -> `24.8.0`
  - chartboost: 9.8.3 -> `9.11.0`
  - pangle: 7.7.0.2 -> `7.8.5.2`
  - vungle: 7.5.0 -> `7.6.3`
  - applovin: 13.3.1 -> `13.5.1`
  - facebook: 6.20.0 -> `6.21.0`
  - mintegral: 16.9.71 -> `17.0.61`
  - unityads: 4.15.0 -> `4.16.5`
  - inmobi: 10.8.3 -> `11.1.0`
  - aps: 11.0.1 -> `11.1.1`
  - bidmachine: 3.3.0 -> `3.5.1`
  - dt exchange: 8.3.7 -> `8.4.2`
  - ogury: 6.0.1 -> `6.2.1`
  - moloco: 3.10.0 -> `4.4.0`
  - ironsource: 8.9.1 -> `9.2.0`
  - bigo: 5.5.1 -> `5.6.2`
  - line: 2.9.20250110 -> `2.9.20251028`
  - pubmatic: 4.9.1 -> `4.11.0`
- 버그 수정

<br/>

### 5.1.2 (2026-01-06)
* tnkpub SDK 업데이트
  * tnkpub: 7.25.02.0 → 7.25.03.0

<br/>

### 5.1.1 (2025-12-15)
* tnkpub SDK 업데이트
  * tnkpub: 7.25.01.0 → 7.25.02.0

<br/>

### 5.1.0 (2025-12-10)
* RV 신규 네트워크 어댑터 추가 (tnkpub) 및 RV 인하우스 기능 지원
  * tnkpub: 7.25.01.0
* bom 배포방식 지원 ([Link](https://github.com/adiscope/Adiscope-Android-Sample?tab=readme-ov-file#1-1-add-adiscope-module))
* RV/인터스티셜 연동 작업 간소화 기능 지원 ([Link](https://github.com/adiscope/Adiscope-Android-Sample/blob/master/docs/video_simple_integration.md))
* BuildConfig 마이그레이션

<br/>

### 5.0.3 (2026-01-29)
* 버그 수정

<br/>

### 5.0.2 (2026-01-06)
* 인터스티셜 버그 수정

<br/>

### 5.0.1 (2026-01-06)
* `RewardedVideoAd.show(activity)`, `InterstitialAd.show(activity)` 함수 추가
* Max Creative Debugger 비활성화

<br/>

### 5.0.0 (2025-11-27)
* RV 로직 개선
* `adiscopeCore` 모듈에 JNI 기능 추가
* 버그 수정
* MAX 비더 추가
  * Bigo: `5.5.1`
  * Line: `2.9.20250110`
  * Pubmatic: `4.9.1`
* pangle SDK 업데이트
  * 7.2.0.4 -> `7.7.0.2`

<br/>

### 4.5.3 (2025-09-02)
* MAX 비더 제거 (yandex)

<br/>

### 4.5.2 (2025-08-07)
* 오퍼월 마이너 버그 수정

<br/>

### 4.5.0 (2025-07-11)
* Android 15 정책 대응 - 16KB 메모리 페이지 지원
* MAX 비더 제거 (verve)
* 마이너 버그 수정

<br/>

### 4.4.0 (2025-06-24)
* compileSdk 업데이트 `34` -> `35`
* minSdk 업데이트
  * adiscopeCore: `21` -> `23`
  * adapter.admob: `21` -> `23`
  * adapter.pangle: `19` -> `23`
* 네트워크 SDK 업데이트
  * admob: `23.5.0` -> `24.4.0`
  * applovin: `13.0.1` -> `13.3.1`
  * chartboost: `9.8.2` -> `9.8.3`
  * vungle: `7.4.2` -> `7.5.0`
  * pangle: `6.5.0.4` -> `7.2.0.4`
  * meta: `16.9.41` -> `16.9.71`
  * unityads: `4.13.2` -> `4.15.0`
  * smaato: `22.7.1` -> `22.7.2`
  * verve: `3.3.0` -> `3.6.0`
  * inmobi: `10.7.8` -> `10.8.3`
  * aps: `9.10.4` -> `11.0.1`
  * bidmachine: `3.0.1` -> `3.3.0`
  * dt exchange: `8.3.5` -> `8.3.7`
  * ogury: `5.8.0` -> `6.0.1`
  * moloco: `3.6.1` -> `3.10.0`
  * ironsource: `8.7.0` -> `8.9.1`
  * yandex: `7.9.0` -> `7.13.0`
* 마이너 버그 수정
* 오퍼월 UI 개선

<br/>

### 4.3.2 (2025-06-16)
* 마이너 버그 수정

<br/>

### 4.3.1 (2025-05-28)
* 버그 수정

<br/>

### 4.3.0 (2025-05-22)
* 버그 수정 및 성능 개선
* 오퍼월 UI 수정 (edge-to-edge)

<br/>

### 4.2.2 (2025-06-16)
* 마이너 버그 수정

<br/>

### 4.2.1 (2025-05-28)
* 버그 수정

<br/>

### 4.2.0 (2025-04-18)
* 네트워크 SDK 업데이트
  * mobvista: 16.8.61 → `16.9.41`
  * pangle: 6.3.0.4 → `6.5.0.4`
  * verve: 3.1.0 → `3.3.0`
  * unityads: 4.12.4 → `4.13.2`
* MAX 3rd party bidder 추가
  * chartboost: `9.8.2.1`
  * ironsource: `8.7.0.0.0`
  * yandex: `7.9.0.1`
* 버그 수정

<br/>

### 4.1.5 (2025-03-31)
* 버그 수정

<br/>

### 4.1.4 (2025-03-25)
* 버그 수정

<br/>

### 4.1.3 (2025-03-07)
* MAX 비더 추가 - moloco

<br/>

### 4.1.2 (2025-03-05)
* MAX 비더 제거 - moloco

<br/>

### 4.1.0 (2025-02-25)
* 네트워크 SDK 업데이트
  * admob: 22.3.0.0 → `23.5.0.0`
  * chartboost: 9.7.0 → `9.8.2`
  * pangle: 6.1.0.9 → `6.3.0.4`
  * vungle: 7.3.2 → `7.4.2`
  * applovin(MAX): 12.3.1 → `13.0.1`
* AdmobDF 3rd party bidder SDK 업데이트
  * fan: 6.16.0.0 → `6.18.0.0`
  * mobvista: 16.8.31.0 → `16.8.61.0`
  * pangle: 5.6.0.3.0 → `6.1.0.9.0`
  * vungle: 7.3.2.0 → `7.4.2.0`
* MAX 3rd party bidder SDK 추가 및 업데이트
  * admob: 22.3.0.0 → `23.5.0.0`
  * fan: 6.16.0.2 → `6.18.0.1`
  * mobvista: 16.8.31.0 → `16.8.61.1`
  * pangle: 6.1.0.9.0 → `6.3.0.4.0`
  * vungle: 7.3.2.2 → `7.4.2.1`
  * unityads: 4.6.1.0 → `4.12.4.0`
  * inmobi: 10.7.5.0 → `10.7.8.1`
  * bidmachine: 3.0.0.0 → `3.0.1.2`
  * verve: 3.0.2.0 → `3.1.0.0`
  * smaato: 22.5.0.0 → `22.7.1.1`
  * ogury: 5.6.2.2 → `5.8.0.0`
  * moloco: 3.0.1.0 → `3.3.0.1`
  * aps: 9.10.1.1 -> `9.10.4.0`
  * fyber(DT Exchange): `8.3.5.0`
* 버그 수정

<br/>

### 4.0.1 (2025-02-26)
* 버그 수정
* 네트워크 어댑터 버전 업데이트
  * chartboost: 9.7.0.1 → `9.7.0.3`
  * max: 12.3.1.6 → `12.3.1.7`
  * pangle: 6.1.0.9.1 → `6.1.0.9.3`

<br/>

### 4.0.0 (2025-02-19)
* 오퍼월 개편
* MAX 3rd party bidder 추가
  * Google Admanager: `22.3.0.0`

<br/>

### 3.10.6 (2025-02-26)
* 버그 수정
* 네트워크 어댑터 버전 업데이트
  * chartboost: 9.7.0.1 → `9.7.0.2`
  * pangle: 6.1.0.9.1 → `6.1.0.9.2`
  * max: 12.3.1.5 → `12.3.1.6.1`

<br/>

### 3.10.5 (2025-02-17)
* RV 버그 수정

<br/>

### 3.10.4 (2025-01-14)
* MAX - fyber(DT Exchange) 어댑터 제거

<br/>

### 3.10.3 (2024-12-20)
* `Rewarded Video` 버그 수정

<br/>

### 3.10.2 (2024-11-26)
* 프로가드 이슈 수정
  * 난독화 규칙 추가

<br/>

### 3.10.1 (2024-11-14)
* RV 크래시 이슈 수정
  * admob 이닛 시 간헐적으로 비딩 정보가 비어있는 경우의 예외 조건 처리

<br/>

### 3.10.0 (2024-11-14)
* compileSdk 업데이트 (33 -> `34`)
* 이벤트 페이지 추가 ([AdEvent](https://github.com/adiscope/Adiscope-Android-Sample?tab=readme-ov-file#ad-event))
* applovin, mobvista, fan 어댑터 미지원
  * 기연동 되어있는 매체의 경우 해당 어댑터의 의존성 제거 필요
* 버그 수정

<br/>

### 3.9.4 (2025-01-14)
* MAX - fyber(DT Exchange) 어댑터 제거

<br/>

### 3.9.3 (2024-11-26)
* 프로가드 이슈 수정
  * 난독화 규칙 추가

<br/>

### 3.9.2 (2024-10-15)
* max unityads bidder SDK 버전 원복 (`4.12.2` -> `4.6.1`)

<br/>

### 3.9.0 (2024-09-27)
* 코어 SDK(`adiscopeCore`)의 minSdk 업데이트 (15 -> 21)
* Adapter Version Check Log 추가 ([링크](https://github.com/adiscope/Adiscope-Android-Sample/blob/master/README.md#1-2-add-required-network-module))
* Rewarded Callback 시 지정한 값이 전달 되도록 추가
* unityads 어댑터 미지원
    * 기연동 되어있는 매체의 경우 해당 어댑터의 의존성 제거 필요
* chartboost SDK 업데이트
    * 9.3.1 -> `9.7.0`
* pangle SDK 업데이트
    * 5.6.0.3 → `6.1.0.9`
* AdmobDF 3rd party bidder SDK 업데이트
    * mobvista: 16.5.91.0 → `16.8.31.0`
    * pangle: 5.6.0.3.0 → `6.1.0.9.0`
* MAX 3rd party bidder SDK 업데이트
    * mobvista: 16.5.91.0 → `16.8.31.0`
    * pangle: 5.6.0.3.0 → `6.1.0.9.0`
    * unityads: 4.6.1.0 → `4.12.2.0`
    * inmobi: 10.6.6.0 → `10.7.5.0`
    * bidmachine: 2.7.0.0 -> `3.0.0.0`
    * verve: 2.20.0.0 -> `3.0.2.0`
* 버그 수정 및 성능 개선

<br/>

### 3.8.4 (2025-01-14)
* MAX - fyber(DT Exchange) 어댑터 제거

<br/>

### 3.8.1 (2024-08-07)
* RV 오류 수정

<br/>

### 3.8.0 (2024-07-23)
* 오퍼월 어뷰징 제어 기능 고도화
* 오퍼월 내 RV 영역 고도화 및 버그 수정
  * 플로팅 버튼 UI/UX 개선
* Vungle SDK 업데이트
  * Vungle Adapter: 7.1.0.0 → `7.3.2.0`
  * Admob Adapter: 22.3.0.3 → `22.3.0.4`
  * Admob Mediation Vungle Sdk: 7.1.0.0 -> `7.3.2.0`
  * Max Mediation Vungle Sdk: 7.1.0.0 -> `7.3.2.2`
* Applovin SDK 업데이트
  * Applovin Adapter: 12.1.0.1 → `12.3.1.0`
  * Max Adapter: 12.1.0.4 → `12.3.1.0`
* MAX 3rd party bidder 추가
  * APS: `9.10.1.1`
  * BidMachine: `2.7.0.0`
  * DT Exchange: `8.2.7.1`
  * Ogury: `5.6.2.2`
  * Moloco: `3.0.1.0`

<br/>

### 3.7.0 (2024-05-29)
* 오퍼월 내 RV 영역 추가
  * 우측 하단의 플로팅 버튼 클릭 시 RV 광고 시청 및 리워드 제공
  * 애디스콥 어드민 설정으로 플로팅 버튼 노출 제어
* AdmobDF 3rd party bidder 추가 (Vungle, Mobvista)
  * Admob Adapter: 22.3.0.2 -> 22.3.0.3
* Ironsource 어댑터 미지원
  * 기연동되어 있는 매체의 경우 해당 어댑터의 의존성 제거 필요
* RV 버그 수정
  * getXb3TraceId()의 NullPointerException 이슈 수정

<br/>

### 3.6.3 (2024-04-25)
* RV 버그 수정  
  * RV에서 isLoaded를 true로 반환하였으나 show fail이 발생하는 이슈 수정

<br/>

### 3.6.0 (2024-04-05)
* 어뷰징 방지를 위한 에뮬레이터 오퍼월 진입 제어 기능 추가
* MAX 3rd party bidder 추가 (UnityAds)
* AdmobDF 3rd party bidder 추가 (Pangle, Fan)

<br/>

### 3.5.1 (2024-03-19)
* setVolumeOff 지원 네트워크 확장 (Applovin, MAX, Mobvista)

<br/>

### 3.5.0 (2024-03-15)
* MAX 3rd party bidder 추가 (Inmobi)
* 오퍼월 버그 수정

<br/>

### 3.4.0 (2024-02-02)
* MAX 3rd party bidder 추가 (Verve)

<br/>

### 3.3.2 (2023-12-22)
* 네트워크 SDK 버전 최신화 및 어댑터 버전 업데이트
  * applovin(waterfall): 11.9.0 -> 12.1.0
  * chartboost: 9.2.1 -> 9.3.1
  * ironsource: 7.5.1 -> 7.5.2
  * max(applovin bidding): 11.9.0 -> 12.1.0
    * smaato: 22.1.1.0 -> 22.5.0.0
    * fan: 6.13.7.0 -> 6.16.0.0
  * mobvista: 16.4.31 -> 16.5.91
  * pangle: 5.1.0.8 -> 5.6.0.3
  * vungle: 6.12.1 -> 7.1.0
  * unityads: 4.2.1 -> 4.6.1
* 비디오 볼륨의 on/off 기능 추가

<br/>

### 3.3.1 (2023-12-05)
* 오퍼월 광고 목록 버그 수정

<br/>

### 3.3.0 (2023-11-29)
* Rewarded Interstitial 추가
* Admob Dynamic Floor 추가
* 오퍼월 신규 광고 강조 추가
* admob, ironsource, smaato SDK 버전 업데이트
  * admob: 20.6.0 -> 22.3.0
  * ironsource: 7.2.1 -> 7.5.1
  * smaato(max bidder): 22.1.0 -> 22.1.1
* max 어댑터 구조 변경 및 tapjoy, inmobi, smaato 어댑터 제거
  * smaato는 max 어댑터에 통합되었음
  * tapjoy, inmobi는 미지원하는 네트워크로 제거
  * (전) max 연동 시 비더로 포함되는 모든 워터폴 어댑터의 연동 필요
  * (후) max 연동 시 비더로 포함되는 네트워크의 물량 제공.   
     비더로 포함되는 네트워크의 워터폴 운영이 필요할 경우 선택적으로 연동 필요

<br/>

### 3.1.0 (hotfix v2) (2023-11-17)
* adiscopeAndroid 업데이트 1.1.8 -> 1.1.9
* 구글 플레이스토어 정책 사항 반영을 위한 오퍼월 화면의 앱링크 스킴 제거

<br/>

### 3.1.0 (hotfix) (2023-11-10)
* MAX Adapter 업데이트 11.9.1 -> 11.9.2
  * Inmobi bidder 제외

<br/>

### 3.1.0 (2023-08-17)
* MAX 3rd party bidder 추가 (Google Bidding - Admob)
* chartboost SDK 업데이트 8.4.2 -> 9.2.1
* 아래 함수 호출시, 이니셜라이즈 실패할 경우 인스턴스를 null로 반환 하도록 변경 (`AdiscopeSdk.isInitialize()` 함수로 이니셜라이즈 여부 체크하여 사용 필요) 
  * `AdiscopeSdk.getRewardedVideoAdInstance(act)`
  * `AdiscopeSdk.getInterstitialAdInstance(act)`
  * `AdiscopeSdk.getOfferwallAdInstance(act)`

<br/>

### 3.0.0.0 (2023-05-04)
* MAX 3rd party bidder 추가 (Vungle, Pangle, Tapjoy)

<br/>

### 2.1.8.0 (2023-04-25)
* Tapjoy Interstitial 추가
* Offerwall 상세화면 바로가기 기능 추가 (딥링크, 앱링크)

<br/>

### 2.1.7.2 (2023-03-16)
* RV, Interstitial 실 로드 대기시간 지표 추가
* RV 성능 개선
* 이니셜라이즈 함수 추가

<br/>

### 2.1.7.1 (2023-03-02)
* 앱러빈 다이나믹 비드 소스 네트워크 추가 및 수정

<br/>

### 2.1.7.0 (2023-02-20)
* 앱러빈 다이나믹 비드 보완
* Offerwall 상세화면 바로가기 기능 추가 (함수 호출)
* NetworkSdk 업데이트

<br/>

### 2.1.6.0 (2022-12-22)
* 앱러빈 다이나믹 비드 적용

<br/>

### 2.1.5.0 (2022-12-16)
* Offerwall 멀티 유닛 적용
* adcolony adapter 삭제

<br/>

### 2.1.4.0 (2022-10-04)
* 신규 네트워크 pangle 추가
* 사용성 개선 및 이슈 수정

<br/>

### 2.1.3.1 (2022-08-03)
* Offerwall 신규 아이템 reward 단위 이슈 수정

<br/>

### 2.1.3.0 (2022-07-29)
* 광고 네트워크 SDK 업데이트 AppLovin
* 오퍼월 신규 상품(CPCA) 출시 
* 오퍼월 에러코드 주체변경

<br/>

### 2.1.2.1 (2022-07-12)
* 광고 네트워크 SDK 업데이트 Vungle, Fan

<br/>

### 2.1.2.0 (2022-06-24)
* RV Adapter 이슈 수정
* 광고 네트워크 SDK 업데이트
* UnityAds Interstitial 추가

<br/>

### 2.1.1.0 (2022-04-29)
* RV Adapter 구조 변경
* Offerwall UI 개선
* ironsource manual load 방식으로 개선

<br/>

### 2.1.0.0 (2022-04-01)
* chartboost RV 추가
* Vungle Interstitial 추가
* UnityAds, Ironsource sdk update
* 기타 이슈 대응 및 기능 개선

<br/>

### 2.0.9.0 (2022-03-05)
* 구글 가족정책 대응
* admob, mobvista, vungle sdk update
* RV, Offerwall 이슈 대응 및 기능 개선

<br/>

### 2.0.8.0 (2021-12-30)
* Android 12 대응 및 기능개선

<br/>

### 2.0.7.1 (2021-11-19)
* RV video show NPE 수정

<br/>

### 2.0.7.0 (2021-11-15)
* IronSource sdk version up
* Vungle sdk version up
* RV 기능 개선

<br/>

### 2.0.6.1 (2021-11-03)
* ADID 비활성화 안내 문구 변경

<br/>

### 2.0.6.0 (2021-10-22)
* Android 12 네트워크 이슈 대응(UnityAds, Fan)
* Mobvista Sub Thread 이슈 대응

<br/>

### 2.0.5.0 (2021-10-01)
* Android 12 adid 제거 대응
* Fan bidding kit 기능 추가 
* 인터스티셜 구조개선

<br/>

### 2.0.3.3 (2021-09-14)
* adid invalid 체크 제거

<br/>

### 2.0.3.2 (2021-09-07)
* RV load 시 네트워크 sdk 이니셜라이즈 시간도 타임아웃 시간으로 포함

<br/>

### 2.0.3.1 (2021-08-12)
* 오퍼월 구매형 아이템 이슈 수정

<br/>

### 2.0.3 (2021-07-26)
* CPS 탭 분리
* 구매한도 리스트 제어

<br/>

### 2.0.2 (2021-06-24)
* RV 안정화
* 전 network timeout 추가

<br/>

### 2.0.1 (2021-06-08)
* RV hotfix
* admob timeout 추가

<br/>

### 2.0.0 (2021-06-02)
* RV 구조 변경

<br/>

### 1.6.6 (2021-03-17)
* RV 네트워크 버전 업데이트

<br/>

### 1.6.5.1 (2021-02-19)
* 오퍼월 문의하기 이슈 수정

<br/>

### 1.6.5 (2021-02-16)
* 일부 세팅 환경에서 무한로딩 이슈 수정
* target sdk 30 버전 이슈 대응

<br/>

### 1.6.4 (2021-01-12)
* 신규 네트워크 (tapjoy, applovin) 추가
* 에러메시지 고도화
* 버전관리 기능 추가
* 기타 사용성 개선

<br/>

### 1.6.3 (2021-01-05)
* 이슈 수정
  * (RV, Interstitial 최초가 진입시 ADID 가져 오지 못하는 이슈 수정)

<br/>

### 1.6.2 (2020-12-02)
* 이슈 수정 (오퍼월 최초 진입시 ADID 가져 오지 못하는 이슈 수정)

<br/>

### 1.6.1 (2020-11-24)
* target sdk version 30 대응
* adcolony sdk version 변경 : 4.1.4 -> 4.3.0
* ironsource sdk version 변경 : 6.16.1 -> 7.0.3
* 기타 사용성 개선

<br/>

### 1.6.0 (2020-11-13)
* 멀티인스턴스 체계 적용
* 멀티인스턴스 체계 적용으로 안한 각 네트워크사의 adapter 구조 변경

<br/>

### 1.5.9 (2020-10-22)
* 안드로이드 target sdk version 30 대응이 반영 된 각 네트워크 sdk 버전으로 update
* vungle, fan, admob, unityads

<br/>

### 1.5.8 (2020-10-12)
* 특정 유니티 앱 환경에서 오퍼월>참여목록>도움말>궁금해요 버튼 클릭시 크래쉬 발생하는 오류 수정

<br/>

### 1.5.7 (2020-09-28)
* 리워드비디오 시청시 드물게 userId 필드가 누락되는 버그 수정

<br/>

### 1.5.2 (2020-08-20)
* 구글보안정책 위반사항 수정 (X509Certificate 관련 수정)

<br/>

### 1.5.1 (2020-08-12)
* 오퍼월 - 버그 수정

<br/>

### 1.5.0 (2020-08-06)
* 오퍼월 - 기능 개선

<br/>

### 1.1.7 (2020-06-23)
* Interstitial 광고 타입 추가 및 Interstitial-Admob 네트워크 추가
* 오퍼월 - 획득보상 표시 정책 변경
* 오퍼월 - 문의하기 기능 개선

<br/>

### 1.1.6 (2020-06-02)
* Adcolony network sdk 업데이트 : 3.3.10 -> 4.1.4 (for targetSdkVersion 29 requirement)
* Ironsource network sdk 업데이트 : 6.6.5 -> 6.16.1 (for targetSdkVersion 29 requirement)
* Fan network sdk 업데이트: 5.5.0 -> 5.9.0 (for targetSdkVersion 29 requirement)
* changed offerwallAd.show API interface

<br/>

### 1.1.5 (2020-05-15)
* Vungle network sdk 업데이트 : 6.4.11 -> 6.5.3 (use androidx)
* Mobvista network sdk 업데이트 : 9.12.7 -> 13.1.1 (use androidx)
* Vungle, Mobvista 연동가이드 설명 변경
  * Vungle, Mobvista 새버전을 사용하기위해서는 앱내에 androidx 라이브러리가 포함되어야합니다.
  * 앱 환경에 따라서 androidx migration이 필요할 수 있습니다. (https://developer.android.com/jetpack/androidx/migrate)

<br/>

### 1.1.4 (2020-03-30)
* Adiscope sdk 내에서 google adid 추출에 실패하면 RuntimeException이 발생되도록 변경됨
* setUserId API의 userId 파라미터의 32자 length 제한이 제거됨(하지만 length가 너무 클 경우 문제가 발생할 소지가 있습니다)

<br/>

### 1.1.1 (2020-02-27)
* Adiscope sdk 빌드시 코드축소/난독화에 R8 사용하던 것을 제거함
* Adiscope sdk 및 Vungle network의 난독화 설정 일부 변경

<br/>

### 1.1.0 (2020-02-14)
* Adiscope sdk 배포 방식을 maven repository로 변경 및 연동가이드 수정