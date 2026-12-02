# 찾을건대 (KUfinders) Android

건국대학교 서울캠퍼스 구성원을 위한 분실물·습득물 공유 앱의 Android 클라이언트입니다. 사용자는 분실물과 습득물을 게시하고, 캠퍼스 지도에서 건물별 습득물을 찾고, 작성자와 채팅으로 연락할 수 있습니다. 서버가 계산한 유사 게시글 추천과 푸시 알림, 건물을 떠날 때 소지품을 알려 주는 분실물 예방 알림을 제공합니다.

| 항목 | 값 |
| --- | --- |
| 패키지 | `com.ku.lostandfound` |
| 버전 | `1.2.0` (versionCode `12`) |
| 지원 OS | Android 8.0 (API 26) 이상, targetSdk 36, compileSdk 37 |
| 가입 대상 | `@konkuk.ac.kr` 이메일 인증 사용자 |

## 주요 기능

- **회원**: 약관 동의, 건국대 이메일 인증 회원가입, 로그인, 비밀번호 재설정, 회원 탈퇴
- **게시판**: 분실물·습득물 등록, 수정, 해결 완료 처리, 카테고리 필터, 사진 첨부, 내 게시글 조회
- **캠퍼스 지도**: 건물을 선택해 습득물을 필터링하고 확대·이동하며, 게시글 위치를 건물과 층 단위로 지정
- **검색**: 분실물과 습득물 통합 검색
- **유사 게시글 추천**: 게시글 상세에서 서버의 매칭 결과(`/api/v1/lost-items/{id}/matches`, `/api/v1/found-items/{id}/matches`)를 유사도와 함께 표시하고, 알림 설정에서 유사 게시글 알림과 유사도 기준을 조절
- **댓글**: 등록, 본인 댓글 수정·삭제
- **채팅**: 게시글 작성자와 1:1 실시간 채팅(STOMP over WebSocket), 읽음 표시, 채팅방 나가기
- **알림**: Firebase Cloud Messaging 푸시(채팅, 댓글, 유사 게시글), 알림함, 알림 설정
- **분실물 예방 알림**: 선택한 건물에서 일정 시간 머문 뒤 떠나면 소지품을 알려 주는 기능입니다. 기본값은 꺼짐이며, 지오펜스와 Open-Meteo 강수 예보를 사용합니다.
- **안전**: 게시글 신고, 사용자 차단·차단 해제, 차단 목록
- **관리자**: 대시보드, 신고 처리, 회원 이용 제한, 게시글 관리, 작업 이력

## 기술 스택

| 분류 | 사용 기술 |
| --- | --- |
| 언어·빌드 | Kotlin 2.2.10, Android Gradle Plugin 9.4.1, Gradle Version Catalog, JDK 21 (Gradle daemon toolchain), Java/Kotlin 바이트코드 11 |
| UI | Jetpack Compose (BOM 2025.10.00), Material 3, Navigation Compose, Core SplashScreen, Pretendard 글꼴 |
| 아키텍처 | ViewModel, Kotlin Coroutines, Compose 상태(`mutableStateOf`), 일부 `StateFlow` |
| 네트워크 | Retrofit 2.11, OkHttp 4.12, Gson, OkHttp WebSocket 기반 STOMP 클라이언트 |
| 푸시 | Firebase Cloud Messaging (Firebase BOM 35.0.0) |
| 위치 | Google Play Services Location (Geofencing) |
| 외부 데이터 | OpenStreetMap 기반 캠퍼스 지도 데이터(ODbL), Open-Meteo 날씨 API |
| 테스트 | JUnit 4, kotlinx-coroutines-test, Mockito, OkHttp MockWebServer, Compose UI Test, Espresso, AndroidX Test Orchestrator |

## 시스템 구성

```text
┌──────────────────────── Android 앱 ────────────────────────┐
│  Compose 화면 (ui/*)  ──  ViewModel  ──  network/*        │
│        │                                   │  Retrofit    │
│  MainNavGraph (Navigation)                 │  STOMP/WS    │
│        │                                   │              │
│  data/ (캠퍼스 지도 JSON, 설정)     notification/ (FCM)     │
│  reminder/ (지오펜스, 예방 알림)                           │
└──────────────┬──────────────────────┬──────────────┬──────┘
               │ HTTPS REST / WebSocket│ FCM          │ HTTPS
               ▼                       ▼              ▼
       Finders Server API        Firebase Cloud   Open-Meteo
   (인증, 게시글, 매칭, 채팅,     Messaging        (캠퍼스 고정 좌표
    알림, 신고·관리자)                              강수 예보)
```

- **인증**: 로그인 후 받은 Access/Refresh Token을 `TokenManager`가 관리합니다. `RetrofitClient`의 인터셉터가 인증 헤더를 붙이고, 만료 시 재발급 요청을 하나로 묶어 처리합니다.
- **세션 소유권**: 요청과 응답, 푸시 알림은 로그인 세션 세대로 소유자를 확인합니다. 계정을 바꾼 뒤 이전 계정의 응답이나 알림이 화면에 반영되지 않습니다.
- **게시글 등록**: 같은 기기에서 중복 제출을 막고, 응답을 받지 못한 등록은 기기 내 기록(`PostCreationJournal`)으로 확인을 안내합니다.
- **지도**: `app/src/main/assets`의 캠퍼스 경계, 건물, 경로 JSON을 Compose Canvas로 그립니다. 지도 화면에는 `© OpenStreetMap` 출처 링크가 표시됩니다.
- **예방 알림**: 위치·체류 기록과 소지품 설정은 기기에만 저장하고 서버로 보내지 않습니다. 날씨 조회에는 캠퍼스 고정 좌표만 사용합니다.

## 프로젝트 구조

```text
finders-android/
├── app/
│   ├── build.gradle.kts            # 앱 모듈 설정 (버전, SDK, 의존성)
│   ├── google-services.json        # Firebase 클라이언트 설정
│   ├── proguard-rules.pro          # Release R8 보존 규칙 (Retrofit/Gson 모델)
│   └── src/
│       ├── main/
│       │   ├── assets/             # 캠퍼스 지도 데이터 (OpenStreetMap, ODbL)
│       │   ├── java/com/ku/lostandfound/
│       │   │   ├── MainActivity.kt
│       │   │   ├── data/           # 캠퍼스 지도 저장소, 차단 이름 캐시, 표시 설정
│       │   │   ├── network/        # Retrofit API, 모델, 토큰·세션, STOMP 채팅 클라이언트
│       │   │   ├── notification/   # FCM 수신, 알림 표시, 기기 등록
│       │   │   ├── reminder/       # 분실물 예방 알림 (지오펜스, 날씨, 복구 Job)
│       │   │   ├── serialization/  # 게시글 JSON 매핑
│       │   │   ├── ui/             # Compose 화면과 ViewModel
│       │   │   │   ├── admin/  board/  chat/  component/  found/  location/
│       │   │   │   ├── login/  lost/  navigation/  notification/  passwordreset/
│       │   │   │   └── post/  profile/  search/  signup/  theme/
│       │   │   ├── util/           # 지도 좌표 계산
│       │   │   └── viewmodel/      # 게시글 작성 ViewModel, 등록 기록
│       │   └── res/
│       ├── debug/                  # Compose 미리보기 (Debug 전용)
│       ├── test/                   # JVM 단위·회귀 테스트
│       └── androidTest/            # 계측 테스트 (Compose UI, 알림, 예방 알림)
├── docs/
│   ├── TESTING.md                  # 테스트 실행 방법과 검증 결과
│   └── ios-android-ui-parity-audit.md  # iOS와의 화면 비교
├── tools/
│   ├── README.md                   # Release R8 Retrofit/Gson 프로브 실행 방법
│   └── release_probe_mapping.py
├── gradle/libs.versions.toml       # 의존성 버전 카탈로그
└── settings.gradle.kts
```

### 캠퍼스 지도 데이터

| 파일 | 내용 |
| --- | --- |
| `konkuk_campus_boundary.json` | 캠퍼스 경계. OpenStreetMap 데이터(ODbL)이며 생성 정보는 파일의 `generator`, `copyright` 항목에 있습니다. |
| `konkuk_buildings_full_coordinates.json` | 건물 외곽 좌표와 층수. OpenStreetMap/overpass-turbo GeoJSON에서 추출했습니다(`source` 항목). |
| `konkuk_path_coordinate.json` | 캠퍼스 경계 안으로 자른 보행 경로(`source`, `clipping_rule` 항목) |

OpenStreetMap 데이터는 [ODbL](https://www.openstreetmap.org/copyright) 조건에 따라 출처를 표시해야 합니다.

## 개발 환경과 빌드

### 요구 사항

- Android Studio (AGP 9.4.1을 지원하는 버전)
- JDK 21
- Android SDK Platform 37
- Google Play Services가 있는 에뮬레이터 또는 기기 (지도 예방 알림, FCM)

### 빌드

```powershell
git clone https://github.com/KU-404-Finders/finders-android.git
cd finders-android

.\gradlew.bat :app:assembleDebug          # Debug APK
.\gradlew.bat :app:assembleRelease        # Release APK (R8, 운영 서명 없음)
.\gradlew.bat :app:bundleRelease          # Release AAB (운영 서명 없음)
```

macOS·Linux에서는 `./gradlew`를 사용합니다. 저장소에는 운영 서명 설정이 없으며, Release 산출물의 서명과 Google Play 배포는 출시 담당자가 별도로 진행합니다. 서버 주소는 `network/RetrofitClient.kt`의 `BASE_URL`에 정의되어 있습니다.

## 테스트

```powershell
.\gradlew.bat :app:testDebugUnitTest          # JVM 단위·회귀 테스트
.\gradlew.bat :app:connectedDebugAndroidTest  # 계측 테스트 (에뮬레이터·기기 필요)
.\gradlew.bat :app:lintDebug                  # 정적 분석
```

- 계측 테스트는 AndroidX Test Orchestrator로 테스트마다 앱 데이터와 권한을 초기화합니다.
- `ReleaseRetrofitProbeTest`처럼 실행 인자가 필요한 테스트는 일반 실행에서 건너뜁니다. 실행 방법은 [docs/TESTING.md](docs/TESTING.md)와 [tools/README.md](tools/README.md)를 참고하세요.

### 검증 현황

[docs/TESTING.md](docs/TESTING.md)에 기준 커밋, 회차별 결과, 산출물 해시, 미검증 사항, 알려진 제한을 정리했습니다. 요약은 다음과 같습니다.

- `1.2.0 / 12` 출시 후보에서 JVM 테스트 342건 통과, Debug·Release 빌드 성공, R8 Release 프로브 `OK (2 tests)`
- 에뮬레이터 계측: API 34(7·10인치 태블릿)와 API 37(폰)에서 영향 범위 계측 통과
- **미검증**: 운영 서명, 운영 서버와 실제 Firebase 푸시, 갤럭시 실기기 팝업, 캠퍼스 실제 위치 알림, iOS 실제 화면 비교, Google Play 백그라운드 위치 심사

## 관련 저장소

| 저장소 | 설명 |
| --- | --- |
| [finders-android](https://github.com/KU-404-Finders/finders-android) | Android 클라이언트 (이 저장소) |
| [finders-ios](https://github.com/KU-404-Finders/finders-ios) | iOS 클라이언트 |
| [finders-server-api](https://github.com/KU-404-Finders/finders-server-api) | 서버 API |

iOS와의 화면 비교 결과는 [docs/ios-android-ui-parity-audit.md](docs/ios-android-ui-parity-audit.md)에 있습니다.

## 기여

이 저장소 `develop` 브랜치의 Git 커밋 작성자입니다. 병합 커밋을 제외한 커밋 수를 기준으로 했습니다(`git shortlog -sn --no-merges`).

| 커밋 작성자 | 커밋 수 |
| --- | ---: |
| Chae Minji | 58 |
| Jaewon Yoon | 2 |
| hyungyu-02 | 2 |

팀원별 역할과 iOS·Server 저장소의 기여는 각 저장소와 팀 자료를 참고하세요. 전체 이력은 `git log`로 확인할 수 있습니다.

## 라이선스와 출처

- 지도 데이터: © OpenStreetMap contributors, [ODbL](https://www.openstreetmap.org/copyright)
- 날씨 데이터: [Open-Meteo](https://open-meteo.com/) (비상업 이용 조건)
- 글꼴: Pretendard
