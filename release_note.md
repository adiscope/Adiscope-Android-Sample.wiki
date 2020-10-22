Release Note
==========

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
