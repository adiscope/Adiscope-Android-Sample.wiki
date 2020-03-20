Release Note
==========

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
