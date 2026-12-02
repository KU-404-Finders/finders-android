# 테스트와 검증

이 문서는 찾을건대 Android 앱의 테스트 실행 방법과 지금까지의 검증 결과를 정리한다. 기존의 `docs/production-release-verification.md`, `docs/finders-android-v1.2.0-verification.md`, `docs/edge-to-edge-verification.md`와 `CODERABBIT_STABILITY_REVIEW.md`의 검증 결과, 기준 커밋, 미검증 사항, 알려진 제한을 한 곳에 모았다. 회차별 원문은 Git 이력에서 확인할 수 있다.

```powershell
git show 31e3bdb4ccdc6421b9f78cf35a2ebf240c1211a6:docs/production-release-verification.md
git show 31e3bdb4ccdc6421b9f78cf35a2ebf240c1211a6:docs/finders-android-v1.2.0-verification.md
git show 31e3bdb4ccdc6421b9f78cf35a2ebf240c1211a6:docs/edge-to-edge-verification.md
git show 31e3bdb4ccdc6421b9f78cf35a2ebf240c1211a6:CODERABBIT_STABILITY_REVIEW.md
```

표기: **VERIFIED**는 기록된 실행에서 통과, **NOT VERIFIED**는 수행하지 않았거나 확인할 수 없었던 항목이다. 아래의 과거 결과는 각 기록 당시의 소스와 산출물에 대한 것이며 현재 소스에서 다시 실행한 결과가 아니다.

## 1. 테스트 실행 방법

저장소 루트의 Windows PowerShell 기준이다.

| 목적 | 명령 |
| --- | --- |
| JVM 단위 테스트 전체 | `.\gradlew.bat :app:testDebugUnitTest` |
| Debug 빌드 | `.\gradlew.bat :app:assembleDebug` |
| Release 빌드(R8, 미서명) | `.\gradlew.bat :app:assembleRelease :app:bundleRelease` |
| 정적 분석 | `.\gradlew.bat :app:lintDebug` |
| 계측 테스트(에뮬레이터·기기 연결 필요) | `.\gradlew.bat :app:connectedDebugAndroidTest` |
| 공백 오류 검사 | `git diff --check` |

- 계측 테스트는 Android Test Orchestrator와 `clearPackageData=true`로 테스트마다 앱 데이터와 런타임 권한을 초기화한다(`app/build.gradle.kts`).
- 아래 테스트는 실행 인자가 있을 때만 본문을 실행하고, 일반 `connectedDebugAndroidTest`에서는 assumption으로 건너뛴다. 연결 계측 XML은 이를 `failure` 태그로 기록할 수 있다.

| 테스트 | 실행 방법 |
| --- | --- |
| `ReleaseRetrofitProbeTest` (2건) | Release APK의 R8 DEX로 Retrofit/Gson 변환을 검증한다. [tools/README.md](../tools/README.md)의 `releaseProbe=before/after` 절차를 따른다. |
| `ChatPushSessionRestoreTest` | `am instrument`를 두 번 직접 실행한다. `-e pushRestorePhase seed` 다음 `-e pushRestorePhase restore`이며 단계 사이의 앱 데이터를 유지한다. |
| `UiParityCaptureTest` 화면 저장 | `-e captureParityUi true`로 실행하면 화면 캡처를 남긴다. 캡처 목록은 [ios-android-ui-parity-audit.md](ios-android-ui-parity-audit.md)에 있다. |

## 2. 버전과 산출물 구분

| 버전 | 상태 |
| --- | --- |
| `1.0.5 / 6` | PR #10·#11 안정성 수정 당시의 앱 버전 |
| `1.1.1 / 8` | Gson 보존 규칙 수정 전 Release. R8 프로브의 `before` 기준(커밋 `55b4b0f7b12e5ae536d70fa2d0b40f2ae1c9f4fd`) |
| `1.1.2 / 9` | 기존 테스트 버전. v1.2.0 통합 검증과 Edge-to-edge 검증의 산출물 다수가 이 메타데이터로 빌드됐다. |
| `1.2.0 / 10` | 이전 출시 후보. AAB가 Play Console에 업로드됨 |
| `1.2.0 / 11` | 이전 출시 후보. AAB가 Play Console에 업로드됨. PR #18 리뷰 반영과 iOS UI 통일 변경은 포함하지 않는다. |
| `1.2.0 / 12` | **현재 Gradle 설정이자 출시 후보**(2026-11-28 승인). PR #18 리뷰 반영과 iOS UI 통일 변경을 포함한다. 운영 서명과 Play Console 업로드는 출시 담당자가 직접 진행한다. |

### 산출물 SHA-256

모든 Release APK·AAB는 운영 서명이 없는 로컬 검증용이다.

| 시점 | 버전 | 산출물 | SHA-256 |
| --- | --- | --- | --- |
| **현재 후보** (2026-11-28) | 1.2.0 / 12 | 미서명 Release APK | `32a8b7f539442f95fa6081e3721e2883b7715e8e0e890ab388f4d838012b18c4` |
| **현재 후보** (2026-11-28) | 1.2.0 / 12 | 미서명 AAB | `3f678bc9668f61030637830041a2c6f58deacfc5ace56ac163b6879058b1f000` |
| PR #18 1차 R8 프로브 입력 | 1.2.0 | Release APK | `9060f3bdc8f1b4470458145559bd97cdeddd456826d46bd1fe2a0ba0f666cfc8` |
| 과거 (코드 12로 올리기 전) | 1.2.0 / 11 | 미서명 AAB | `60bc7da639520773a79b42bbe810663c7ef4e5bed199e301346068e8093b9fb2` |
| 과거 (CHAT 수신자 검증) | 1.1.2 / 9 | Release APK | `75c8c5ee4edfdec0e948505697abad4fe6bc6652474d71f11b0bf55f77a026f2` |
| 과거 (CHAT 수신자 검증) | 1.1.2 / 9 | AAB | `cbb3347c8310d4cc895abbc1b9c54bc4023ac631a280ccc9ca413e2057dfb88b` |
| 과거 (CHAT 수신자 검증) | 1.1.2 / 9 | 계측 APK | `be4ec293b233f9f087618a0a8964c7f9b85827077d2486e0ef54b2e86dfa3a56` |
| 과거 (최종 독립 리뷰 수정) | 1.1.2 / 9 | Release APK / AAB | `6eef9bd1ad14922b675045251aa7ebd8566585b844fff9b373e1d67db94d836e` / `4ac81aacb72f957c201ad85f954f8543c9f36c2c58f061dd1cdead2171edc2a0` |
| 과거 (코드 리뷰 후속 수정) | 1.1.2 / 9 | Release APK / AAB | `70ed8fb5f9d6743e5962820de05f0ff485a30ed97d180660bace583120a63a05` / `17f0489d205884a4cf76fff1bc7416974ab9d7b9d2db4415a3539515615e650d` |

현재 후보와 같은 APK로 7인치 API 34에서 EdgeToEdge 3건(2회)과 예방 알림 계측 5건(2회), 10인치 API 34에서 EdgeToEdge 3건이 통과했다.

## 3. 기준 커밋

| 검증 회차 | Android | iOS `main` | Server `main` |
| --- | --- | --- | --- |
| 현재 문서 정리 | `develop` `31e3bdb4ccdc6421b9f78cf35a2ebf240c1211a6` (PR #18 병합) | 참조하지 않음 | 참조하지 않음 |
| PR #18 리뷰 반영 1~4차 (2026-11-28) | `feature/ios-parity-stability` `f1a331ff4b7a367998373057b606f8e081842904`와 후속 변경. 기준 `origin/develop` `8fbb680fb8fd74f1818019e2fc06a0bbaab0da8a` | `665ff149e2f2c63beb4478b004eec7796043c5b0` | `f68cafb2b4e50564cd179cd20432a5deb28c83fb` |
| 프로덕션 통합 검증·CHAT 수신자 검증 | `8fbb680fb8fd74f1818019e2fc06a0bbaab0da8a` | `665ff149e2f2c63beb4478b004eec7796043c5b0` | `f68cafb2b4e50564cd179cd20432a5deb28c83fb` |
| v1.2.0 통합 검증·최종 독립 리뷰 | `8fbb680fb8fd74f1818019e2fc06a0bbaab0da8a` | `665ff149e2f2c63beb4478b004eec7796043c5b0` | GitHub `e561a15c1a7a7e49579c775ee8d987ae3da85741` (로컬 `b57700f1dc9fa2450be94ce5c6629a1fa98a20f8`) |
| Edge-to-edge 검증 | `8fbb680fb8fd74f1818019e2fc06a0bbaab0da8a` | 참조 불필요 | 참조 불필요 |
| PR #11 추가 리뷰 | `fix/coderabbit-stability` `eb2cf7c396e200ce55f6fb9a88228ddaf4fb6b7f` | - | 로컬 소스 읽기 전용 |
| PR #10 안정성 수정 | `f477274` | - | 로컬 소스 읽기 전용 |

동기화 제한: v1.2.0 통합 검증 중 Android fetch는 SSH 22, iOS·Server fetch는 HTTPS 443 연결 제한으로 실패했다. 이때는 GitHub에서 원격 브랜치의 전체 SHA를 확인하고, Server 계약은 고정 SHA의 원격 파일을 직접 읽었다. 이후 회차에서는 HTTPS fetch와 `pull --ff-only`로 iOS·Server가 최신임을 확인했다.

## 4. 최신 검증 결과 (`1.2.0 / 12`, PR #18 4차 반영 후)

| 항목 | 결과 |
| --- | --- |
| JVM 전체 | **VERIFIED.** 342건 통과, 실패 0 |
| Debug·Release 빌드, `git diff --check` | **VERIFIED.** 성공 |
| `SimilaritySliderEditTest` (API 37 폰, 실제 슬라이더) | **VERIFIED.** 7/7 통과 |
| 변이 확인 | 동일값 비교를 Mutex 밖에서 하는 변이에서 JVM 1건과 슬라이더 계측 1건이 실패해, 테스트가 해당 결함을 잡는 것을 확인했다. |

### PR #18 회차별 결과

| 회차 | JVM | 계측 및 기타 |
| --- | --- | --- |
| 1차 | 326건 통과 | API 37 `phone_360_800`에서 LeaveReminderPermission, EdgeToEdgeInputFixture, RestoredEditNavigation, ParityAttribution, ParityInteraction, ProfileSupportContact, ChatTabHeader, SearchScreenLoading, AuthNavigationRegression 32건과 `UiParityCaptureTest` 4건 통과. Release DEX에서 등록 응답의 `success`(`java.lang.Boolean`)·`message`·`errors`·`data` 필드명이 유지됨을 확인 |
| 1차 추가 | 327건 통과 | 계측 전체 75건 중 71건 통과. 실행 인자가 필요한 3건(`ReleaseRetrofitProbeTest` 2, `ChatPushSessionRestoreTest` 1)은 assumption 처리, `LeaveReminderPermissionTest` 미리보기 1건은 5초 대기 초과(해당 클래스만 다시 3회 실행해 모두 2/2 통과, Open-Meteo 네트워크 의존). `UiParityCaptureTest` 폰·7인치·10인치 각 11/11. R8 Gson 프로브 `OK (2 tests)` |
| 2차 | 333건 통과 | `ReviewRound2UiTest` 6/6. 영향 범위 계측 `UiParityCaptureTest` 11, `ChatTabHeaderTest` 2, `ParityAttributionTest` 2, `ParityInteractionTest` 8, `LeaveReminderPermissionTest` 2, `LeaveReminderPersistenceTest` 3, `SearchScreenLoadingTest` 5, `AuthNavigationRegressionTest` 6, `MainTabNavigationTest` 7, `ChatPushAccountSwitchTest` 2 통과. `ProfileSupportContactTest`는 3건 중 2건 통과(아래 환경 문제 참조) |
| 3차 | 338건 통과 | `SimilaritySliderEditTest` 4/4, `LeaveReminderPermissionTest` 2, `LeaveReminderPersistenceTest` 3. 24시간 복구 제한은 주입한 시계로만 검증 |
| 4차 | 342건 통과 | `SimilaritySliderEditTest` 7/7 |

계측 테스트 격리: 오케스트레이터 적용 전에는 이전 실행의 `POST_NOTIFICATIONS granted=true`가 남아 있었다. 적용 후 `LeaveReminderPermissionTest` → `ChatPushAccountSwitchTest` → `TestIsolationProbeTest`가 각각 다른 프로세스에서 실행됐고, 프로브가 권한 거부 상태와 세션 없음을 확인했다.

## 5. 검증 이력 요약

| 회차 | 버전 | JVM | 계측 | R8 Release 프로브 |
| --- | --- | ---: | --- | --- |
| PR #10 안정성 수정 | 1.0.5 / 6 | 49 | 미실행(ADB 기기 없음) | - |
| PR #11 추가 리뷰 | 1.0.5 / 6 | 77 | 미실행 | - |
| v1.2.0 통합 검증 기준선 | 1.1.2 / 9 | 295 | API 35: 48 통과, Release 전용 1건은 별도 실행 | `OK (1 test)` |
| 코드 리뷰 후속 수정 | 1.1.2 / 9 | 307 | API 37: 51 | `OK (2 tests)` |
| 최종 독립 리뷰 수정 | 1.1.2 / 9 | 314 | API 37: 53 | 2/2 |
| Edge-to-edge | 1.1.2 / 9 | 314 | API 34 7인치: 58건 중 56 통과, Release 전용 2건 건너뜀 | 2/2 별도 통과 |
| CHAT 수신자 검증 | 1.1.2 / 9 | 317 | FCM 계측 13건과 세션 저장·복원 2단계 통과 | 이전 결과 재사용 |
| PR #18 1~4차 | 1.2.0 / 12 | 326 → 342 | 위 4절 | `OK (2 tests)` |

### 주요 수정과 회귀 테스트

| 영역 | 확인한 동작 | 회귀 테스트 | 실환경 |
| --- | --- | --- | --- |
| 세션·인증 | 갱신 결과 공유, 401·403 만료, HTTP 400은 `success=false`와 두 가지 토큰 거절 문구가 정확히 일치할 때만 만료, 로그아웃 정리 후 로그인 | `SessionPushRegressionTest`, `AdditionalAuthRegressionTest`, `RefreshSessionPolicyTest`, `AuthRequestOrderTest` | NOT VERIFIED |
| 알림함·설정 | 계정 전환 시 상태 초기화, 이전 계정 응답 무시, 자동 갱신 스냅샷 | `InboxRegressionTest`, `AdditionalInboxRegressionTest`, `NotificationSimilarityDraftTest` | NOT VERIFIED |
| 게시판·채팅·댓글 | 응답 순서 역전, 방별 나가기, 댓글 연속 수정 직렬화 | `BoardChatRegressionTest`, `AdditionalMajorRegressionTest`, `CommentDeletionRaceRegressionTest` | NOT VERIFIED |
| 관리자 | 검색어를 유지한 후속 페이지, 중복 처리, 대시보드 집계 | `NavigationAdminRegressionTest`, `AdditionalAdminRegressionTest`, `ReviewRound2UiTest` | 실계정 NOT VERIFIED |
| 게시글 중복 등록 | 사용자 조회 전 잠금, 응답 유실 시 미확정 안내, 기기 내 작성 기록(`PostCreationJournal`), 자동 재전송 차단 | `PostSubmissionRegressionTest` (MockWebServer) | 서버 DB 생성 건수 NOT VERIFIED |
| 게시글 수정 복원 (H-1) | 유형과 ID, 로그인 세션을 함께 저장하고 같은 세션에서만 복원 | `PostSubmissionRegressionTest`, `RestoredEditNavigationTest` | OS 프로세스 종료 후 실계정 복원 NOT VERIFIED |
| 해결 완료 응답 유실 (M-3) | 409·전송 오류 후 세션을 붙인 상세 조회로 확인 | `StatusChangeRefreshRegressionTest` | 실제 Server E2E NOT VERIFIED |
| 차단 사용자 이름 | 서버 이름 → 계정 캐시 → `사용자 #번호` 순 표시, 누락·null·공백 호환 | `BlockedUsersRegressionTest`, R8 프로브 `releasePostWritesAndBlockNames` | 운영 응답 NOT VERIFIED |
| 분실물 예방 알림 | iOS 기준값과 지오펜스 33건 비교(중심 1e-10도, 반경 1e-6m), 중복·역순 ENTER/EXIT, 자정 강수, 부팅 복구, 등록 오류 우선, 24시간 복구 제한 | `LeaveReminderTest`, `LeaveReminderPersistenceTest`, `LeaveReminderPermissionTest` | 캠퍼스 GPS NOT VERIFIED |
| FCM CHAT 수신자 | 수신자 ID 파싱, 세션·계정 일치 시에만 발행, 계정 전환 시 이전 알림과 PendingIntent 취소 | `UnverifiedPushRegressionTest`, `EventSubscriptionLifecycleRegressionTest`, `NotificationDeliveryTest`, `ChatPushAccountSwitchTest`, `ChatPushSessionRestoreTest` | 운영 Firebase NOT VERIFIED |
| 알림함 스와이프 | 드래그 중 콜백 9회 → 자리잡은 뒤 1회 | `ParityInteractionTest` | - |

에뮬레이터 실제 재부팅: API 37의 기능 ON·로그아웃 상태에서 `BOOT_COMPLETED` → 예약 → `SIGN_IN` 종료를 확인했다. API 35의 기능 ON·로컬 합성 로그인 상태에서는 Google Play Services 등록 결과 0 → `MONITORING`을 확인했다. 모두 **VERIFIED**다.

알림 채널 업데이트: API 34 에뮬레이터에서 코드 9를 코드 10 Debug로 업데이트한 뒤의 시스템 중요도는 CHAT 4, COMMENT 3, MATCH 4, 예방 4였다. 예방 테스트 알림의 SystemUI `sysui_heads_up_status`는 `1 → 0`으로 바뀌었다. CHAT·MATCH 팝업과 갤럭시 표시는 NOT VERIFIED다.

## 6. Edge-to-edge

Play Console의 1.1.2(코드 9) Edge-to-edge 경고를 기준으로 점검했다.

- `MainActivity`는 `enableEdgeToEdge()`를 적용한다. 루트 `Scaffold`가 `WindowInsets.safeDrawing`을 계산하고 `MainNavGraph`가 이를 적용·소비한다. 화면별 `imePadding()`은 제거했다.
- `Theme.KUfinders`에서 `android:statusBarColor`와 `android:navigationBarColor`를 제거했다. `core-splashscreen`은 1.2.0으로 올렸다. `aapt2`, `dexdump`, R8 매핑으로 남은 시스템 바·컷아웃 접근이 AndroidX Activity/Core 호환 코드에서 온 것임을 확인했다.
- 높이 480dp 미만 창에서는 회원가입 단계의 버튼 여백을 20dp에서 8dp로 줄였다.

| 환경 | 결과 |
| --- | --- |
| Android 14, 7인치, 세로 제스처 | 로그인 비밀번호 필드 안전 영역 확인. 계측 58건 중 56건 통과(Release 전용 2건 건너뜀) |
| Android 14, 7인치 가로(1920×1200) | 채팅 입력, 게시글 작성·수정 본문, 회원가입 입력 3건 통과. 게시글 본문은 가로에서 스크롤 영역에 맞춰 184dp 이하로 조절 |
| Android 14, 10인치 | 3/3 통과. 이전 회차에서는 IME 대기가 두 번 시간 초과됐다. |
| Android 15, 가로 3버튼·컷아웃 | 테스트 서명 Release에서 회원가입 입력란 확인(키보드 시작 529px, 입력란 하단 353px) |
| Android 16 / API 36 | 회원가입·채팅·게시글 입력 계측 3건 통과. Release에서 로그인 필드 하단 1418px, 키보드 시작 1507px |
| Galaxy SM-S921N / API 37 | Debug 설치와 실행 요청만 성공. 화면과 키보드 배치는 NOT VERIFIED |

Play Console이 새 번들을 검사한 결과는 NOT VERIFIED다.

## 7. 출시 패키징과 Lint

- 이전 산출물(1.1.2 / 9)에서 `bundletool validate`, ZIP 무결성, APK·AAB DEX 바이트 일치, AAB `PAGE_ALIGNMENT_16K`, APK 16KB ZIP 정렬, 네이티브 라이브러리 16KB ELF 로드 세그먼트 정렬을 확인했다. Manifest는 minSdk 26, targetSdk 36이며 백그라운드 위치 권한을 포함한다.
- `lintDebug`는 오류 0건, 경고 74건, 힌트 6건이다. 경고 분류: KTX·빌드 표기·선언 정리 31(저장 성공 여부가 필요한 동기 `commit()`은 유지), 의존성·SDK 버전 21, 미사용 리소스·밀도 10, EXIF 권고 6, 테스트 경고 3, `applicationContext` 보관 1, `MissingFirebaseInstanceTokenRefresh` 1(앱은 FID 모드와 `onRegistered` 사용), `ConfigurationScreenWidthHeight` 1. 즉시 수정이 필요한 재현 결함은 없었다.

## 8. 미검증 사항

- 운영 서명 빌드, 운영 업로드 키로 서명한 AAB, Play Console 업로드 이후 검사
- 운영 Server의 CHAT `recipientUserId` 계약 배포와 실제 Firebase 푸시(계정 전환, 알림 클릭, 현재 계정 수신)
- 갤럭시 실기기의 Heads-up 팝업, 제조사별 알림 채널 설정, 화면·키보드 배치
- 캠퍼스 실제 위치에서의 진입·체류·이탈 알림과 날씨 조건, 권한 거부·기능 OFF 시 백그라운드 감시 중단
- 실서버 로그인, 신규 가입·인증 메일, 비밀번호 재설정 메일, 실제 채팅 송수신과 읽음 표시
- 게시글 응답 유실·반복 제출 시 서버 DB의 실제 생성 건수
- 운영 Server의 차단 POST·GET `blockedUserName` 응답과 iOS↔Android 차단 이름 교차 확인
- 유사 게시글 추천의 실제 점수, 추천 게시글 이동, MATCH 알림 발송
- 관리자 실계정의 신고 반려, 미처리 집계 감소, Grafana 지표
- iOS 실제 화면과의 시각 비교(Windows 환경이라 iOS 시뮬레이터를 실행하지 못함)
- iOS APNs 종단 동작(백그라운드·종료 상태 알림 내용 제한은 Server와 iOS 후속 작업 필요)
- Google Play 백그라운드 위치 권한 심사, Data safety, 개인정보 처리방침 정합성
- 실제 Play 서비스 장애를 24시간 유지하는 복구 제한 검증, 실제 위치 서비스 토글

## 9. 알려진 제한

- **서버 로그아웃과 재로그인 경합.** Android는 FCM 해제와 서버 로그아웃 정리를 새 로그인보다 먼저 끝내도록 순서를 잡는다(정리 최대 8초, FCM 해제 4초). 그러나 Android의 타임아웃이나 취소가 서버에서 이미 시작된 Redis 삭제를 취소한다고 보장할 수는 없다. 서버 `logout(email)`이 `RT:email`을 조건 없이 삭제하므로, 이전 로그아웃이 새 Refresh Token을 지울 가능성이 남는다. 서버가 대상 토큰이나 세션 ID를 받아 원자적으로 비교 삭제해야 해결된다.
- **게시글 생성 멱등성 없음.** Server의 생성 API에는 멱등성 키 계약이 없다. 앱은 같은 기기에서 중복 전송만 막으며, 응답 유실 후의 저장 여부는 내 게시글과 서버 DB로 확인해야 한다. 작성 기록 정리 직후 프로세스가 종료되면 다음 실행에서 미확정 안내가 한 번 나타날 수 있다(재전송은 없음).
- **CHAT 푸시와 Server 버전.** Android는 수신자 필드가 없는 CHAT을 표시하지 않는다. 구버전 운영 Server에서는 채팅 알림이 오지 않으므로 Server 배포 확인이 출시의 선행 조건이다. COMMENT·MATCH는 수신자 필드가 없어 고정 문구로만 표시한다.
- **예방 알림 채널 중요도.** 이전 빌드는 `finders_leave_reminders` 채널을 `IMPORTANCE_DEFAULT`로 만들었고, Android는 기존 채널의 중요도를 유지한다. 업데이트한 기기에서는 팝업 없이 알림창에만 표시될 수 있으며, 앱이 채널 설정으로 안내한다.
- **지오펜스.** 인접 건물 겹침, GPS·Wi-Fi 정확도, OS 전달 지연, Play 서비스 가용 여부의 영향을 받는다. 앱을 강제 종료하면 다시 실행해야 하고, 24시간을 넘긴 체류는 알림을 만들지 않는다. `PROVIDERS_CHANGED`는 Android 8 이상 매니페스트 수신 예외가 아니어서 위치 서비스 재활성화는 복구 Job의 재시도(최대 24시간)로 처리한다.
- **Open-Meteo.** 무료 API는 비상업 용도와 호출량 제한(일 10,000회 미만 등)이 있다. 캠퍼스 고정 좌표만 보내며 이용자 위치와 인증 정보는 보내지 않는다. 운영 용도와 호출량은 확인하지 못했다.
- **iOS 차단 이름.** 확인 시점의 iOS `BlockReceipt`는 서버 이름을 읽지 않고 로컬 캐시를 사용한다.
- **테스트 환경 불안정.** 에뮬레이터의 System UI 응답 없음 창이 포커스를 차지해 IME 대기가 실패한 적이 여러 번 있었다. 창을 닫고 같은 APK로 다시 실행하면 통과했다. `ProfileSupportContactTest.unavailableMailAppKeepsDialogOpenAndBackDismissesIt`는 한 부팅에서 BACK 입력 대기 중 ANR로 종료됐다. 이전 커밋 빌드도 같은 부팅에서 똑같이 멈췄고 앞선 전체 실행 두 번에서는 통과했다. `EdgeToEdgeSignupTest`는 하드웨어 키보드 AVD에서 실패했고 콜드 부팅 후에는 통과했다. `LeaveReminderPermissionTest` 첫 테스트가 한 번 멈춘 적이 있으며 재현되지 않았다.

## 10. 출시 전 남은 작업

1. 코드 12의 운영 업로드 키 서명과 Play Console 업로드(출시 담당자)
2. 운영 Server의 CHAT 계약 배포 확인과 실제 Firebase·갤럭시 종단 검증
3. 백그라운드 위치 권한 심사 자료(영상, 심사 계정, 안내 문구)와 승인
4. 개인정보 처리방침과 Data safety 갱신. 공개 처리방침은 날씨 제공자로 WeatherKit만 설명하며, Android가 사용하는 Open-Meteo와 접속 로그·보관 기간·메일 위탁 업체 확인이 필요하다.

## 11. 직접 검증 체크리스트

- [ ] 승인된 테스트 환경과 계정 A·B, 관리자 계정 C를 준비한다. 서명이 호환되는 출시 후보를 갤럭시에 설치하고 키보드, 시스템 바, 가입, 로그인, 로그아웃을 확인한다.
- [ ] A 대상 채팅 푸시를 지연시켜 B 로그인 뒤 전달한다. 알림, 소리, 미읽음 신호, 채팅방 이동이 발생하지 않는지 확인한다. B 대상 푸시는 정상 표시와 정확한 채팅방 이동을 확인한다.
- [ ] 신규 계정의 첫 분실물·습득물 등록, 빠른 반복 클릭, 응답 유실 후 API 요청 수와 DB 생성 ID 수를 비교한다. 수정과 해결 완료도 확인한다.
- [ ] 같은 물건의 다른 각도 사진과 비교 물건으로 유사도 점수, 추천 게시글 이동, MATCH 알림을 확인한다.
- [ ] A↔B 실시간 채팅, 읽음 표시, 채팅 목록의 제목·마지막 메시지·시각, 백그라운드 푸시와 탭 이동을 확인한다.
- [ ] 캠퍼스에서 건물 진입, 최소 체류 시간, 이탈 알림, 날씨 조건과 권한 거부·기능 OFF 경로를 확인한다.
- [ ] 신고와 차단 후 게시판 숨김, 기존 대화 보존, 새 통신 제한, 차단 해제를 확인하고 iOS↔Android 차단 이름을 비교한다.
- [ ] C로 신고 상세를 조회하고 반려한 뒤 처리 상태, 미처리 수 감소, Grafana 지표를 확인한다.

## 12. 로컬 증거 파일

검증 원문에 적힌 `build/*.log`, `build/edge-to-edge/`, `build/ui-parity-screenshots/`, `build/parity-focus-first-connected-results/` 등의 로그와 캡처는 검증한 PC의 로컬 산출물이다. `build/`는 `.gitignore` 대상이라 저장소에 포함되지 않는다.
