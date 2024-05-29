# Release Note
> ## Version 3.7.0
> _2023-05-29_
> * 오퍼월 내 RV 영역 추가
>   * 우측 하단의 플로팅 버튼 클릭 시 RV 광고 시청 및 리워드 제공
>   * 애디스콥 어드민 설정으로 플로팅 버튼 노출 제어
> * AdmobDF 3rd party bidder 추가 (Vungle, Mobvista)
>   * Admob Adapter: 22.3.0.2 -> 22.3.0.3
> * Ironsource 어댑터 미지원
>   * 기연동 되어있는 매체의 경우 해당 어댑터의 의존성 제거 필요
> * RV 버그 수정
>   * getXb3TraceId()의 NullPointerException 이슈 수정

> ## Version 3.6.3
> _2023-04-25_
> * RV 버그 수정  
>  * RV에서 isLoaded를 true로 반환하였으나 show fail이 발생하는 이슈 수정

> ## Version 3.6.0
> _2023-04-05_
> * 어뷰징 방지를 위한 에뮬레이터 오퍼월 진입 제어 기능 추가
> * MAX 3rd party bidder 추가 (UnityAds)
> * AdmobDF 3rd party bidder 추가 (Pangle, Fan)

> ## Version 3.5.1
> _2023-03-19_
> * setVolumeOff 지원 네트워크 확장 (Applovin, MAX, Mobvista)

> ## Version 3.5.0
> _2023-03-15_
> * MAX 3rd party bidder 추가 (Inmobi)
> * 오퍼월 버그 수정

> ## Version 3.4.0
> _2023-02-02_
> * MAX 3rd party bidder 추가 (Verve)

> ## Version 3.3.2
> _2023-12-22_
> * 네트워크 SDK 버전 최신화
>   * applovin(waterfall): 11.9.0 -> 12.1.0
>   * chartboost: 9.2.1 -> 9.3.1
>   * ironsource: 7.5.1 -> 7.5.2
>   * max(applovin bidding): 11.9.0 -> 12.1.0
>     * smaato: 22.1.1.0 -> 22.5.0.0
>     * fan: 6.13.7.0 -> 6.16.0.0
>   * mobvista: 16.4.31 -> 16.5.91
>   * pangle: 5.1.0.8 -> 5.6.0.3
>   * vungle: 6.12.1 -> 7.1.0
>   * unityads: 4.2.1 -> 4.6.1
> * 비디오 볼륨의 on/off 기능 추가

> ## Version 3.3.1
> _2023-12-05_
> * 오퍼월 광고 목록 버그 수정

> ## Version 3.3.0
> _2023-11-29_
> * Rewarded Interstitial 추가
> * Admob Dynamic Floor 추가
> * 오퍼월 신규 광고 강조 추가
> * admob (20.6.0 -> 22.3.0), ironsource (7.2.1 -> 7.5.1), smaato(max bidder) (22.1.0 -> 22.1.1) SDK 버전 업데이트
> * tapjoy, inmobi, smaato 어댑터 제거

> ## Version 3.1.0 (hotfix v2)
> _2023-11-17_
> * adiscopeAndroid 업데이트 1.1.8 -> 1.1.9 (구글 플레이스토어 정책 사항 반영을 위한 앱링크 스킴 제거)

> ## Version 3.1.0 (hotfix)
> _2023-11-10_
> * MAX 어댑터 업데이트 11.9.1 -> 11.9.2 (Inmobi bidder 제외)

> ## Version 3.1.0
> _2023-08-17_
> * MAX 3rd party bidder 추가 (Google Bidding - Admob)
> * chartboost SDK 업데이트 8.4.2 -> 9.2.1

> ## Version 3.0.0.0
> * MAX 3rd party bidder 추가 (Vungle, Pangle, Tapjoy)

> ## Version 2.1.8.0
> * Tapjoy Interstitial 추가
> * Offerwall 상세화면 바로가기 기능 추가 (딥링크, 앱링크)

> ## Version 2.1.7.2
> * RV, Interstitial 실 로드 대기시간 지표 추가
> * RV 성능 개선
> * 이니셜라이즈 함수 추가

> ## Version 2.1.7.1
> * 앱러빈 다이나믹 비드 보완 소스 네트워크 추가 및 수정

> ## Version 2.1.7.0
> * 앱러빈 다이나믹 비드 보완
> * Offerwall 상세화면 바로가기 기능 추가 
> * NetworkSdk 업데이트

> ## Version 2.1.6.0
> *  앱러빈 다이나믹 비드 적용

> ## Version 2.1.5.0
> *  Offerwall 멀티 유닛 적용
> *  adcolony adapter 삭제

> ## Version 2.1.4.0
> *  신규 네트워크 pangle 추가, 사용성 개선

> ## Version 2.1.3.1
> *  오퍼월 신규 상품 단위 이슈 수정

> ## Version 2.1.3.0
> *  광고 네트워크 SDK 업데이트 AppLovin
> *  오퍼월 신규 상품(CPCA) 출시 
> *  오퍼월 에러코드 주체변경

> ## Version 2.1.2.1
> _2022-07-12_
> * 광고 네트워크 SDK 업데이트 Vungle, Fan

> ## Version 2.1.2.0
> _2022-06-27_
> * RV Adapter 이슈 수정
> * 광고 네트워크 SDK 업데이트
> * UnityAds Interstitial 추가

> ## Version 2.1.1.0
> _2022-04-28_
> * RV Adapter 구조 변경
> * Offerwall UI 개선
> * ironsource manual load 방식으로 개선

> ## Version 2.1.0.0
> _2022-04-01_
> * chartboost RV 추가
> * Vungle Interstitial 추가
> * UnityAds, Ironsource sdk update
> * 기타 이슈 대응 및 기능 개선


## Version 2.0.9.0
_2022-03-05_
 * 구글 가족정책 대응
 * admob, mobvista, vungle sdk update
 * RV, Offerwall 이슈 대응 및 기능 개선

## Version 2.0.8.0
_2021-12-30_
 * Android 12 대응 및 기능개선
 * RV 및 Offerwall 기능 개선
 * Adiscope Error에 XB3TraceID 추가
 * 구글 정책 대응 으로 query_all_pacakges 권한 제거
 
## Version 2.0.7.1
_2021-11-19_
 * RV video show NPE 수정

## Version 2.0.7.0
_2021-11-15_
 * IronSource sdk version up
 * Vungle sdk version up
 * RV 기능 개선


## Version 2.0.6.1
_2021-11-03_
 * ADID 비활성화 안내 문구 변경


## Version 2.0.6.0
_2021-10-22_
 * Android 12 네트워크 이슈 대응(UnityAds, Fan)
 * Mobvista Sub Thread 이슈 대응

## Version 2.0.5.0
_2021-10-01_
 * fan bidding 추가 
 * 인터스티셜 개선 
 * admob 20.2.0 버전 및 안드로이드 12 대응 


## Version 2.0.3.3
_2021-09-14_
 * adid invalid 체크 제거

## Version 2.0.3.2
_2021-09-07_
 * RV initialize timeout 시간 추가

## Version 2.0.3.1
_2021-08-12_
 * 오퍼월 구매형 아이템 이슈 수정

## Version 2.0.3
_2021-07-26_
 * CPS 탭 분리
 * 구매한도 리스트 제어

## Version 2.0.2
_2021-06-24_
 * 전체 네트워크에 대하여 timeout 설정
 * 안정화

## Version 2.0.1
_2021-06-08_
 * admob timeout 설정

## Version 2.0.0
_2021-06-02_
 * RV 구조 변경

## Version 1.6.6
_2021-03-17_
 * RV 네트워크 버전 업데이트

## Version 1.6.5.1
_2021-02-19_
 * 오퍼월 문의하기 이슈 수정

## Version 1.6.5
_2021-02-16_
 * 일부 세팅 환경에서 무한로딩 이슈 수정 
 * target sdk 30 버전 이슈 대응

## Version 1.6.4
_2021-01-12_
 * 신규 네트워크 (tapjoy, applovin) 추가
 * 에러메시지 고도화
 * 버전관리 기능 추가
 * 기타 사용성 개선

## Version 1.6.3
_2021-01-05_
 * 이슈 수정
 (RV, Interstitial 최초 진입시 ADID 가져 오지 못하는 이슈 수정)

## Version 1.6.2
_2020-12-02_
 * 이슈 수정 (오퍼월 최초 진입시 ADID 가져 오지 못하는 이슈 수정)

## Version 1.6.1
_2020-11-24_
 * target sdk version 30 대응
 * adcolony sdk version 변경 : 4.1.4 -> 4.3.0
 * ironsouece sdk version 변경 : 6.16.1 -> 7.0.3
 * 기타 사용성 개선

## Version 1.6.0
_2020-11-13_
 * 멀티인스턴스 체계 적용
 * 멀티인스턴스 체계 적용으로 안한 각 네트워크사의 adapter 구조 변경

## Version 1.5.9
_2020-10-22_
 * 안드로이드 target sdk version 30 대응이 반영 된 각 네트워크 sdk 버전으로 update 
 * vungle, fan, admob, unityads

## Version 1.5.8
_2020-10-12_
 * 특정 유니티 앱 환경에서 오퍼월>참여목록>도움말>궁금해요 버튼 클릭시 크래쉬 발생하는 오류 수정

## Version 1.5.7
_2020-09-28_
 * 리워드비디오 시청시 드물게 userId 필드가 누락되는 버그 수정

## Version 1.5.2
_2020-08-20_
 * 구글보안정책 위반사항 수정 (X509Certificate 관련 수정)

## Version 1.5.1
_2020-08-12_
 * 오퍼월 - 버그 수정

## Version 1.5.0
_2020-08-06_
 * 오퍼월 - 기능 개선

## Version 1.1.7
_2020-06-23_
 * Interstitial 광고 타입 추가 및 Interstitial-Admob 네트워크 추가
 * 오퍼월 - 획득보상 표시 정책 변경
 * 오퍼월 - 문의하기 기능 개선

## Version 1.1.6
_2020-06-02_
 * Adcolony network sdk 업데이트 : 3.3.10 -> 4.1.4 (for targetSdkVersion 29 requirement)
 * Ironsource network sdk 업데이트 : 6.6.5 -> 6.16.1 (for targetSdkVersion 29 requirement)
 * Fan network sdk 업데이트 : 5.5.0 -> 5.9.0 (for targetSdkVersion 29 requirement)
 * changed offerwallAd.show API interface

## Version 1.1.5
_2020-05-15_
 * Vungle network sdk 업데이트 : 6.4.11 -> 6.5.3 (use androidx)
 * Mobvista network sdk 업데이트 : 9.12.7 -> 13.1.1 (use androidx)
 * Vungle, Mobvista 연동가이드 설명 변경
   * Vungle, Mobvista 새버전을 사용하기위해서는 앱내에 androidx 라이브러리가 포함되어야합니다.
   * 앱 환경에 따라서 androidx migration이 필요할 수 있습니다. (https://developer.android.com/jetpack/androidx/migrate)

## Version 1.1.4
_2020-03-30_
 * Adiscope sdk 내에서 google adid 추출에 실패하면 RuntimeException이 발생되도록 변경됨
 * setUserId API의 userId 파라미터의 32자 length 제한이 제거됨(하지만 length가 너무 클 경우 문제가 발생할 소지가 있습니다)

## Version 1.1.1
_2020-02-27_
 * Adiscope sdk 빌드시 코드축소/난독화에 R8 사용하던 것을 제거함
 * Adiscope sdk 및 Vungle network의 난독화 설정 일부 변경

## Version 1.1.0
_2020-02-14_
 * Adiscope sdk 배포 방식을 maven repository로 변경 및 연동가이드 수정
