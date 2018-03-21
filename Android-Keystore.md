개요

Android KeyStore 파일 생성 절차를 정리 합니다.

키 생성
$ keytool -genkey -v -keystore keystore-name.keystore -alias alias-name -keyalg RSA -keysize 2048 -validity 36500

이름과 성을 입력하십시오.
  [Chahoo Developer]:
조직 단위 이름을 입력하십시오.
  [Development]:
조직 이름을 입력하십시오.
  [CHAHOO Co., Ltd.]:
구/군/시 이름을 입력하십시오?
  [Bundang-gu]:
시/도 이름을 입력하십시오.
  [Seongnam-si]:  Seongnam-si, Gyeonggi-do
이 조직의 두 자리 국가 코드를 입력하십시오.
  [KR]:
CN=Chahoo Developer, OU=Development, O="CHAHOO Co., Ltd.", L=Bundang-gu, ST="Seongnam-si, Gyeonggi-do", C=KR이(가) 맞습니까?
  [아니오]:  y

다음에 대해 유효 기간이 10,000일인 2,048비트 RSA 키 쌍 및 자체 서명된 인증서(SHA256withRSA)를 생성하는 중
        : CN=Chahoo Developer, OU=Development, O="CHAHOO Co., Ltd.", L=Bundang-gu, ST="Seongnam-si, Gyeonggi-do", C=KR
<alias-name>에 대한 키 비밀번호를 입력하십시오.
        (키 저장소 비밀번호와 동일한 경우 Enter 키를 누름):
[keystore-name.keystore을(를) 저장하는 중]


키 정보 확인
$ keytool -v -list -keystore keystore-name.keystore
키 저장소 비밀번호 입력:

키 저장소 유형: JKS
키 저장소 제공자: SUN

키 저장소에 1개의 항목이 포함되어 있습니다.

별칭 이름: alias-name
생성 날짜: 2016. 7. 7
항목 유형: PrivateKeyEntry
인증서 체인 길이: 1
인증서[1]:
소유자: CN=Chahoo Developer, OU=Development, O="CHAHOO Co., Ltd.", L=Bungdang-gu, ST="Seongnam-si, Gyeonggi-do", C=KR
발행자: CN=Chahoo Developer, OU=Development, O="CHAHOO Co., Ltd.", L=Bungdang-gu, ST="Seongnam-si, Gyeonggi-do", C=KR
일련 번호: 77759ee6
적합한 시작 날짜: Thu Jul 07 14:48:26 KST 2016, 종료 날짜: Mon Nov 23 14:48:26 KST 2043
인증서 지문:
         MD5: 1A:9E:69:FC:DC:23:8C:14:54:43:2B:91:E7:84:C1:B8
         SHA1: 74:D9:43:24:88:03:6E:00:2E:A8:54:A2:DC:F4:29:CF:7E:74:44:1D
         SHA256: 06:F7:7B:A7:05:80:23:32:E8:3B:DC:01:DC:50:94:BE:DF:D4:43:31:6B:37:CD:B5:7E:A4:5F:4A:95:2D:8E:BB
         서명 알고리즘 이름: SHA256withRSA
         버전: 3

확장:

#1: ObjectId: 2.5.29.14 Criticality=false
SubjectKeyIdentifier [
KeyIdentifier [
0000: C4 77 48 A0 EE 22 C3 72   F0 78 06 DC B3 D7 01 DF  .wH..".r.x......
0010: 88 5A FC F8                                        .Z..
]
]



*******************************************
*******************************************


참고

https://developer.android.com/studio/publish/app-signing.html

