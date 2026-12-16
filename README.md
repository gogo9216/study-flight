# 공부 비행 · Study Flight

비행기 표를 끊고, 비행하는 동안 공부하는 집중 타이머 앱이에요.

지도에서 목적지를 고르고 여러 항공편 중 하나를 예약하면, 비행 시간이 그대로 공부 시간이 돼요. 비행하는 동안 백색 소음이 흐르고, 지도 위에서 비행기가 목적지를 향해 날아가요. 도착하면 여권에 입국 도장이 찍혀요.

## 다운로드

**[StudyFlight-1.0.apk 내려받기](https://github.com/gogo9216/study-flight/raw/main/StudyFlight-1.0.apk)**

Android 8.0 이상에서 설치할 수 있어요.

## 설치 방법

1. 위 링크를 눌러 휴대폰에서 APK를 내려받아요.
2. 내려받은 파일을 눌러 설치해요.
3. "출처를 알 수 없는 앱" 경고가 나오면 설치를 허용해요. 플레이스토어를 거치지 않은 앱이라서 나오는 정상적인 경고예요.

## 기능

- **목적지 고르기**: 세계 지도에서 42개 도시 중 하나를 고르거나, 공부할 시간(1시간 이하, 1~3시간 등)으로 목적지를 찾아요.
- **항공편 고르기**
  - 직항 이코노미: 쉬지 않고 한 번에 집중해요.
  - 경유편: 50분 공부 + 10분 휴식을 반복해요.
  - 비즈니스 직항: 끝까지 완주하면 금빛 입국 도장을 받아요.
- **탑승권**: 이번 비행에서 공부할 목표와 기내 소리(엔진음, 백색 소음, 핑크 소음, 빗소리)를 골라요.
- **비행 중**: 남은 시간, 공부한 시간, 고도, 속도, 남은 거리를 보여 주고, 기내 방송으로 응원해요.
- **나의 여권**: 오늘, 이번 주, 전체 공부 시간, 누적 거리, 연속 공부 일수, 최근 7일 그래프, 입국 도장을 모아요.
- 인터넷 없이도 작동해요. 비행기 모드에서도 쓸 수 있어요.

기록은 휴대폰 안에만 저장돼요. 앱을 지우면 기록도 함께 사라져요.

## 소스 구조

```
web/        웹 버전 (index.html 한 파일 + 필기체 글꼴)
android/    안드로이드 앱 프로젝트 (web 화면을 WebView로 감싼 앱)
licenses/   글꼴 라이선스
```

앱 화면은 `android/app/src/main/assets/www/index.html`이에요. 웹 버전과 같은 화면이고, 인터넷 없이 작동하도록 글꼴 파일을 앱 안에 넣었어요.

## 직접 빌드하기

필요한 것: JDK 17 이상, Android SDK (platform 35, build-tools 35), Gradle 8.9 이상

```bash
cd android
echo "sdk.dir=/path/to/android-sdk" > local.properties
gradle assembleDebug          # 테스트용 APK: app/build/outputs/apk/debug/
```

배포용(release) APK를 만들려면 내 서명 키 정보를 `android/keystore.properties`에 넣어요. 이 파일과 키 파일은 git에 올라가지 않아요.

```properties
storeFile=내키.keystore
storePassword=비밀번호
keyAlias=별칭
keyPassword=비밀번호
```

```bash
gradle assembleRelease        # app/build/outputs/apk/release/
```

## 출처

- 글꼴: Pinyon Script, Gothic A1, Cormorant Garamond (SIL Open Font License, `licenses/` 참고)
- 지도: Natural Earth 데이터 (퍼블릭 도메인), world-atlas 패키지로 변환
