# Android 빌드 (cocos2d-x 3.17.2)

| 항목 | 값 |
|---|---|
| Gradle / AGP | 8.14.3 / 8.13.0 (JDK 17 이상) |
| compileSdk / targetSdk / minSdk | 36 / 36 / 21 |
| NDK | r28c (28.2.13676358), CMake 3.22 이상 |
| ABI | arm64-v8a(64비트) + armeabi-v7a |
| 16KB 페이지 | 지원 (Android 15 이상, Google Play 요구사항) |

## 빌드

```bash
cd proj.android
echo "sdk.dir=/path/to/android-sdk" > local.properties
./gradlew assembleDebug        # app/build/outputs/apk/debug/app-debug.apk
./gradlew assembleRelease      # 서명 설정 시 서명된 APK
./gradlew bundleRelease        # Google Play용 AAB
```

설정은 모두 `gradle.properties`에 있습니다.

- `PROP_RES_DIR`: APK assets로 들어갈 폴더 (기본값 `../../Resources`)
  예) `./gradlew assembleDebug -PPROP_RES_DIR=/path/to/my_assets`
- `PROP_APP_ABI`: 64비트만 넣으려면 `arm64-v8a`
- 릴리스 서명: `RELEASE_STORE_FILE`, `RELEASE_STORE_PASSWORD`, `RELEASE_KEY_ALIAS`, `RELEASE_KEY_PASSWORD`
- 패키지명: `app/build.gradle`의 `applicationId`
- 앱 이름과 아이콘: `app/res/values/strings.xml`, `app/res/drawable/ic_launcher.xml`

## 구조

- `app/`: 앱 모듈. 네이티브 빌드는 루트의 `CMakeLists.txt`를 사용하고, `Classes/*.cpp`를 자동으로 포함합니다.
- `app/jni/hellocpp/main.cpp`: Android 진입점 (`AppDelegate` 생성)
- `libcocos2dx/`: 엔진 Java 소스(`cocos2d/cocos/platform/android/java`)를 감싸는 라이브러리 모듈. 엔진 폴더는 수정하지 않습니다.
