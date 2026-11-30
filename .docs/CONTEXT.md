# Suda Application 프로젝트 컨텍스트

사실 기준. 코드 변경 시 이 문서도 갱신한다. 상세는 아래 맵의 전용 문서.

| 문서 | 언제 열까 |
|------|-----------|
| **이 파일** | 항상 |
| `CONTEXT_SCREEN.md` | 스크린 추가/수정 |
| `CONTEXT_LOCALE.md` | 앱 언어 태그·로케일 계약 |
| `CONTEXT_STYLE.md` | 타이포·공통 UI |
| `CONTEXT_ROLEPLAY_S2.md` | 롤플레이 플로우·`/rps2` API |
| `CONTEXT_FPM_CUSTOM_URL.md` | FPM URL 패턴 추가 시만 |
| `CONTEXT_IOS.md` | iOS 남은 이슈(StoreKit 등) |
| `KEYSTORE.md` | Android 서명 |
| `CONTEXT_HISTORY.md` | 이력(사실 아님) |

대화에서 **AOS** = Android. iOS는 iOS로 표기.

## 1. 목적
Flutter 교육 앱. AI와 영어로 대화. API는 suda-api (`SudaApiClient`).

**Roleplay는 S2만 현행.** 홈은 시리즈 단위 → `SeriesOverviewScreen` → 에피소드 Play → Tutorial(미완료 시) → Opening → Playing → Ending/Result/Try Again. 복귀는 `RoleplayRouter.popToOverview` → `/series/overview`. 플레이 컨텍스트: `SeriesStateService`.

S1은 단일 RP 단위였고 플레이 경로와 `/roleplay/overview/{id}`는 제거됨. `playing_backup` 없음.

## 2. 빌드·실행

루트에서. `{env}` = `local` | `dev` | `stg` | `prd`. iOS **stg Firebase 없음** → stg iOS 빌드 실패가 정상.

```bash
flutter devices
flutter run --flavor {env} -t lib/main.dart --dart-define=ENV={env} -d <DEVICE_ID>
```

APK 재설치: `adb -s <ID> install -r build/app/outputs/flutter-apk/app-{env}-release.apk` (debug면 `app-{env}-debug.apk`)

### Android
```bash
flutter run --flavor dev -t lib/main.dart --dart-define=ENV=dev -d R59M801MDFM
```
| 별칭 | DEVICE_ID |
|------|-----------|
| **A30** (기본) | `R59M801MDFM` |
| A23 | `R59T901DRQV` |
| A16 | `RF9XB00CX9J` |
| S8 | `ce041714d2f6348e0d` |

- `adb` 미인식: `export PATH=$PATH:~/Library/Android/sdk/platform-tools`
- 패키지: `kr.sudatalk.app` + `.local`/`.dev`/`.stg` (prd는 suffix 없음)
- local HTTP: `android/app/src/local` cleartext
- release: R8 ON. AGP 9 호환 `android.builtInKotlin=false`·`android.newDsl=false` 유지. `facebook_app_events`만 `android/build.gradle.kts`에서 Kotlin 플러그인을 먼저 넣는다(AGP 9이면 SDK가 Kotlin을 생략함).

### iOS
```bash
# 시뮬 없으면
xcrun simctl boot "iPhone 17"   # 또는 UDID
open -a Simulator
flutter run --flavor dev -t lib/main.dart --dart-define=ENV=dev -d 541F3961-8182-4414-9065-678C697363DF
```
- 기본 시뮬: iPhone 17 `541F3961-8182-4414-9065-678C697363DF`
- Bundle ID: Android와 동일 규칙 (stg는 골격만)
- Firebase plist·Google URL scheme: 빌드가 `ios/scripts/copy_google_service_info.sh`로 처리. **수동 스왑 금지**
- `--no-codesign`은 `flutter run`에 없음(시뮬 OK)
- **열린 이슈:** `getInitialMessage` hang → `main()` 2초 timeout 유지. 근본 원인 수정 후에도 timeout은 유지
- 마이크: Opening Start에서만 요청. iOS `PERMISSION_MICROPHONE=1` + `NSMicrophoneUsageDescription` 필수
- 남은 작업(stg Firebase 등): `CONTEXT_IOS.md`
- ASC 업로드:
```bash
flutter build ipa --flavor {env} -t lib/main.dart --dart-define=ENV={env}
xcrun altool --upload-app --type ios -f build/ios/ipa/suda.ipa --apiKey "$(cat ~/.appstoreconnect/key_id)" --apiIssuer "$(cat ~/.appstoreconnect/issuer_id)"
```
  키는 git 밖 `~/.appstoreconnect/private_keys/AuthKey_*.p8` + `key_id` + `issuer_id`

| 증상 | 조치 |
|------|------|
| Firebase not initialized | `ios/Runner/Firebase/`에 해당 env plist |
| 구글 로그인 시 앱 종료 | `Info.plist` URL scheme / 클린 재빌드 |
| 검정 스플래시 무한 | `getInitialMessage` 2초 timeout |
| `iOS … is not installed` | Xcode → Settings → Platforms |

## 3. 환경 (`lib/config/app_config.dart`)

| ENV      | API | CDN | Google server client (idToken) |
|----------|-----|-----|--------------------------------|
| local    | `http://10.0.2.2:8083` (AOS 에뮬; iOS는 `localhost`/`IOS_LOCAL_API_URL`) | `https://cdn.dev-sudatalk.kr` | local/dev 공용 Web† |
| dev      | `https://api.dev-sudatalk.kr` | 상동 | † |
| stg(TBD) | `https://api.stg-sudatalk.kr` | 상동 | Android도 미비 |
| prd      | `https://api.sudatalk.kr` | `https://cdn.sudatalk.kr` | prd Web |

† local/dev: `558349443875-ceevp4cjf86ubp0p066qm5hsujukljg4…` / prd: `841694444330-g8gn852m4somers2668v46k3mm69p7dg…` (`app_config.dart` 원천)

- AOS Google 문자열: `android/app/src/{env}/res/values/strings.xml`
- iOS Firebase 원본: `ios/Runner/Firebase/GoogleService-Info.{local,dev,prd}.plist` → 빌드 시 전체 복사 → `Runner/GoogleService-Info.plist`
- **회원 이원화:** non-prod idToken aud=558349 Web / prd aud=841694 Web. Firebase(FCM)는 841694 plist 유지
- **iOS Sign-In (local/dev):** `GoogleSignIn.{local,dev}.plist`(GCP 558349 iOS OAuth) → `generated_google_signin_client.dart` → `AuthService.clientId`
- URL scheme: `Info.plist`에 841694×3 + 558349×2 (`register_google_signin_url_schemes.sh`)

## 4. 인증·API

구조: `lib/api/suda_api_client.dart` → HTTP `lib/api/client/suda_http_client.dart` · 엔드포인트 `lib/api/endpoints/*` · DTO `lib/models/*`. `lib/services/suda_api_client.dart`는 re-export.

- **Google:** `AuthService.signInWithGoogle()` → idToken → `loginWithGoogle()` JWT
- **Apple:** `signInWithApple()` — identityToken·**raw nonce**(요청은 SHA-256 hex)·최초 email/fullName. `POST /v1/auth/apple`. provider=`apple`(이메일 같아도 별계정). `authorizationCode`는 로그인 필수 아님
- **Custom (iOS 심사):** LoginScreen 중앙 로고 **5연타**(진입 애니 완료 후) → Email/Password dialog → `POST /v1/auth/custom` `{ id, password, deviceId }`. **ENV 제한 없음**(local/dev/stg/prd 모두, iOS만). 응답·후처리는 Apple과 동일(`SudaAuthTokens` → `saveTokens` → `onSignIn`)
  - iOS: local/dev/prd. AOS: **dev/prd only** (local·stg AOS 미지원)
  - AOS Services ID: `AppConfig.appleServicesId`. redirect → 서버가 `signinwithapple` intent
  - Login UI: **iOS는 Apple 위**, **AOS는 Google 위**
- JWT·deviceId: `TokenStorage` (secure storage). deviceId는 최초 1회 생성
- 정적 UI l10n: `lib/l10n/app_en.arb`가 canonical이고 `flutter gen-l10n` 생성물도 같은 디렉터리에 커밋한다. 지원 locale은 `en`, `ko`, `pt`(ID는 generic `pt`, 문구는 브라질 포르투갈어), `es_419`, `ja`, `zh_Hans`, `zh_Hant`, `fr`, `de`, `it`, `vi`, `th`, `id`, `ms`, `fil`, `hi`, `ar`, `tr`, `ru`, `pl`, `nl`.
  - Flutter fallback 요건으로 `app_es.arb`는 `es_419`, `app_zh.arb`는 `zh_Hans`와 locale ID 외 동일하게 유지한다. `l10n.yaml`은 기본 fallback `en`과 중남미 스페인어 선택을 위해 `es_419`를 우선한다.
  - AOS 13+ 앱 언어 목록: `android/app/src/main/res/xml/locales_config.xml` + Manifest `android:localeConfig`. 위 21개만 등록(하이픈 태그 `es-419`/`zh-Hans`/`zh-Hant`). 폴백 전용 `es`/`zh`는 목록에 넣지 않음.
  - `LANGUAGE_TAG`가 있으면 `MaterialApp.locale`과 `LanguageUtil`은 그 태그를 쓴다. 없으면 기기 로케일. 동적 콘텐츠 조회는 태그 원문 → primary → `en` (`CONTEXT_LOCALE.md`). 스토어 가격은 기기/스토어 로케일.
  - **[강제] UI 문자열 추가·변경 시 전체 locale 확장:** 사용자/작업 입력이 `en`·`ko`·`pt`만 있어도, agent는 “나머지 언어 번역할까?”를 **묻지 말고** 위 지원 locale **전부(21개)**의 `app_*.arb`에 동일 키를 즉시 작성·저장한다. `en`을 의미 canonical로, `ko`/`pt`를 문맥 참고로 쓰며, 키·`@` metadata·placeholder 이름/타입·`@@TIME@@`·의도된 개행·ICU 형태를 보존한다. `app_es.arb`는 `es_419`와, `app_zh.arb`는 `zh_Hans`와 locale ID 외 동기화한다. 저장 후 `flutter gen-l10n`까지 수행하고, 생성 Dart도 커밋 대상에 포함한다. 부분 locale만 남기는 것은 금지.
- `UserDto`: provider/sub/name/email/`imgPath`, 통계, `metaInfo`(`SudaJson`). `upsertMetaInfo` / `hasMetaInfoValue`. `imgPath` null/empty는 1번 노랑 `#FFB700` (`UserImgPath.fallbackColor`)
- Main 복귀 시 `_syncUserOnMainRouteReturn` → `GET /v1/users`. Profile 헤더는 `GET /v1/users/my-profile` (id/name/imgPath/currentLevel/likePoint/friendCount). 헤더 아바타 탭 → `ChangeProfileImageScreen`, pop은 Profile. Progress 탭은 `GET /v2/users/progress` (streak/words/`progressPercentage`/currentLevel/`claimableRewardLevel`/`claimableCharacterRewardId`/`claimedCharacters`/`neighborCharacters`/`achievements`) — 탭만 재조회 가능. 기존 `/v1/users/profile` 클라 폐기. 수령 초상 전체는 `claimedCharacters`, SUDA 이웃은 `neighborCharacters`(캐릭터당 보유 카탈로그의 가장 앞 장, 순서는 claimed에서 그 캐릭터의 첫 등장). 업적은 Progress. 활동 업적(PG·HI·TA·SC·ON·SE·PH·SP·CC·PP·SK·SB, 최대 레벨 SE 5·PH·PP 3·PG·HI·SB 2·그 외 4)은 `profileAchievements`. 이 코드 목록 밖 활동 업적은 칸에서 제외한다. 받을 레벨이 여러 개면 뱃지는 지금 받는 레벨이고, 받은 뒤 다음 레벨로 바뀐다. 탭 팝업 뱃지는 칸에 보인 레벨의 다음 레벨이고, 0레벨이면 1레벨, 마지막 레벨이면 그 뱃지다. 칸 순서는 달성 랭킹, Claim 가능(PG·HI·TA·SC·ON·SE·PH·SP·CC·PP·SK·SB), 수령 완료, 미해금(랭킹 0회 다음 활동 0레벨). 내 프로필은 기본 앞 6칸(2줄). 제목 행 우측 24 `click_to_expand.png`로 전부 펼치고 `click_to_fold.png`로 접는다. 3줄째부터 높이는 220ms `easeInOut`, 위쪽 기준. 다른 사용자 프로필은 토글 없이 해금 칸 전부. Claim은 글자 폭 알약(`#0CABA8`, 흰 글자)이고 `POST /v1/users/activity-achievements/{code}/claim` 후 `LikeProgressEffect`, 이어서 progress·내 프로필 재조회. LEVEL_UP 선물은 `POST /v1/users/character-rewards/claim`. 다른 사용자 프로필은 `GET /v2/users/{userId}/profile`(헤더+progress+`subscribedYn`+`claimedCharacters`+`neighborCharacters`+`relationStatus`). 친구 목록 `GET /v1/users/friends`. 쓰기는 `POST /v1/users/friends/{targetUserId}` · `POST …/accept` · `POST …/reject` · `DELETE …/request` · `DELETE …/{targetUserId}`. 내 프로필 Friends 칸만 `FriendsScreen`(타인 친구 목록 없음). Character Full Screen은 `GET /v1/characters/{id}` (`CONTEXT_SCREEN.md`). 본인 id의 appPath `/profile/{userId}`는 GNB Profile.
- Tutorial 실노출: `POST /v1/users/tutorial-shown` (실패 무시). 1→2·2→3은 `POST /v1/users/tutorial-1-to-2` · `tutorial-2-to-3` (Lab `preview` 제외, 세션에서 앞으로 넘긴 단계만, 실패 무시). 유저당 최초 1회는 서버 meta `TUTORIAL_1_TO_2` · `TUTORIAL_2_TO_3`
- Series Overview 첫 진입: `POST /v1/users/first-overview` + 클라 `FIRST_OVERVIEW=Y` 즉시 주입

### 에너지
- **simple** `GET /v1/users/energy/simple`: 배지·Playing·구독 상태 등. 상품 플래그 없음
- **detail** `GET /v1/users/energy/detail?screen=…`: 팝업 오픈·팝업 재조회·구매 후만
- Playing 중 **사용자 발화 처리마다** 1 소비. Start 시 소비 없음
- 구독 아이콘: `lib/utils/energy_icon.dart`. 배지 `EnergyHeaderBadge`(글래스 타이머 pill + 번개/∞, 높이 **40**·`centerRight`로 헤더 X/뒤로와 세로 중앙). 팝업 `showEnergyInfoPopup`
- 배지 pill: 충전중·0 → 흰 60% `mm:ss`(`lastAutoChargedAt`+30분), Full → 민트 영어 `Full`, 무제한 → 민트 남은시간 + `unlimited.png`/`unlimited_sub.png`. 숫자 `0`만 `#E60000`. 잔여·00:00 재조회는 기존 `energy_timer_refetch` / simple GET
- `EnergyOfferScreen`: `home`·`opening`·`opening_insufficient`·`playing`·`playing_insufficient`·`overview`·`lab`. Overview 배지 탭 detail `screen=overview`
- 비가시(비활성 탭·위 라우트)면 타이머·GET 중단. 결제 성공은 `EnergyRefreshBus`로 추가 GET 없이 반영
- Playing 0/402 → `showPlayingEnergyInsufficientPopup` → `endRoleplay`면 Wait 레이어(세션 유지)
- Opening Start `sessionId=='0'` → Out of Energy 바텀시트(`out_of_energy_bottom_sheet.dart`). detail `subscriptionEverYn`으로 Premium CTA 분기. Playing 에너지 0: 세션 첫 차단은 유도 시트(`playing_energy_induction_sheet.dart`) → See options/이후는 동일 충전 시트에 Playing 헤더(웃는 Betty + Keep the conversation going, `playingHeader`). Wait「충전되면 다시 올게요」→ **rootNavigator로 Main까지 pop** 후(~350ms), 스택에 상위 라우트 없을 때만 Home에서 푸시 유도 바텀시트(`PendingOutOfEnergyPushReminder`). 유도·충전·푸시유도 chrome 동일(blur 40 + black 30% + soft Sweep 1px, 투명 0% 없이 floor·하단 seam으로 끊김 완화). Paywall도 simple `subscriptionEverYn`으로 체험 CTA/Caption 분기(대상만 Try 7 days free + 연/월 결제 안내)
- 팝업 INAPP 탭: `POST /v1/impressions/products` (팝업 생명주기 내 동일 키 1회)
- Enable Notifications 슬롯: SUDA-1252 이후 detail `showEnablePushFreeChargeYn` 항상 N → 팝업 미노출(구버전 포함). 클라 슬롯 코드·Setting>Notification(`PushAgreement`)은 유지. 과거 조건은 `Y` **그리고** `screen` ∈ {`home`,`opening`,`opening_insufficient`}

### 홈·시리즈
- `GET /v3/home/contents` → banners, seriesList, restYn, notiboxUnreadYn, rankBadgeYn, profileBadgeYn, `firstRpRecommend`(없으면 null). 시리즈 언어는 서버가 사용자 meta `TARGET_LANGUAGE`로 정한다. 없으면 `EN`. `RestStatusService`에 rest·배지 동기화. 랭킹·프로필 점은 알림 점과 별개. 구버전 응답에 필드가 없으면 `N`. meta `TARGET_LANGUAGE`가 바뀐 채 메인으로 돌아오면 Home을 다시 받는다
- `GET /v3/home/badges` → `rankBadgeYn`, `profileBadgeYn`만. 홈·알림·프로필 탭 진입과 메인 복귀 시 이 값으로 GNB 점을 덮는다. 랭킹 탭은 `POST /v1/rank/seen` 다음. 늦게 온 응답은 버린다
- 썸네일 탭 → `SeriesRouter.pushOverview`. 카테고리 페이징 `GET /v2/home/series`
- rest 중 Overview 진입 시 `RestOverlay` (`shouldShowRestOverlay`)

### 알림함
- `GET /v1/users/notification` (`readYn`, `sendFinishedAt` 30일). 읽음 `POST …/notification/{id}/read`
- GNB 빨간 점: 종은 `notiboxUnreadYn`. 랭킹·프로필은 `rankBadgeYn`·`profileBadgeYn`. 랭킹 탭을 열어 `POST /v1/rank/seen`이 `recordedYn=Y`면 랭킹 점만 끈 뒤 `GET /v3/home/badges`로 맞춘다. 보상 수령 후에도 같은 badges 조회. 미수령 랭킹 보상이 있으면 phase와 무관하게 점이 켜진다. 없으면 COLLECT에서 그 period를 한 번도 안 봤거나 마지막으로 본 스냅샷과 등수 숫자가 다를 때. 프로필 점은 배포 이후 지급된 레벨업 미수령(이후 업적도 같은 세트). 배포 전 지급분은 점이 없고, 현재 period를 막는 기준은 없다. Like만 변한 등수는 점이 아니다

기타 엔드포인트 세부는 코드·`CONTEXT_ROLEPLAY_S2.md` API 표. 버전 체크: `VersionCheckService` — `GET /v1/latest-version`은 `version`·`forceUpdateYn`·`skipOnboardingTutorialYn`·`skipRoleplayTutorialYn`. skip은 최신 행이고 없거나 `Y`가 아니면 `N`. `skipOnboardingTutorialYn=Y`면 이름 저장 후 홈(완료 meta는 안 씀). `skipRoleplayTutorialYn=Y`면 오버뷰에서 Opening(완료 meta는 안 씀). 강제 업데이트(`forceUpdateYn==Y`이고 최신이 더 높음) 또는 네트워크 실패 시 팝업 후 종료, 통과 후에만 JWT. 스토어 이동은 iOS `https://apps.apple.com/app/id6798914572`, Android는 패키지명 Play Store.

## 5. 앱 아이콘
원본 `assets/images/app_icon.png`. `flutter pub run flutter_launcher_icons` (`pubspec.yaml`).

## 6. 스토리지
- **캐시** (`getTemporaryDirectory` 등): 다시 받을 수 있는 것. OS/캐시삭제로 사라져도 됨. **이미지 작업 전 캐시 사용 여부 확인**
- **보존** (`getApplicationDocumentsDirectory` / SharedPreferences): 녹음·설정 등. 로그아웃/초기화 때만 삭제
- **CDN 썸네일** (`lib/utils/cdn_thumbnail.dart`, `lib/widgets/cdn_thumb_image.dart`): 원본 path `…/zj66s0.png` → `{stem}_{size}.{ext}` (`_300` 현행, `_150` Profile 아바타 등, `_500` enum 예약) 후 `cdnBaseUrl` prepend. 파생 파일이 없으면 원본. 슬롯 `CdnThumbSlot`→`CdnThumbSize`.
  - **작은 노출** (`CdnThumbImage`): Home 가로 행·Similar Topic 3열(`HomeSeriesDto.thumbnailImgPath`)·Episode 탭 좌측 카드(`RpS2SeriesEpisodeDto.thumbnailImgPath`)·Profile 히스토리 그리드(`RpS2SimpleHistoryDto.imgPath`, `_300`)·Profile 아바타(`MyProfileDto.imgPath`, `CdnThumbSlot.profileAvatar` `_150`)·GNB 아바타(`UserDto.imgPath`, `gnbAvatar` `_150`)·랭킹 아바타(`RankEntryDto.imgPath` CDN path, `rankAvatar` `_150`)·Change Profile Image 그리드(`characterImgPath`, `characterReward` `_150`). **Change Profile Image 상단 미리보기**와 **Reward Unboxing** 큰 캐릭터(`characterImgPath`)는 `_150` 없이 CDN **원본**만 (`CdnThumbUrl.original`). Unboxing 컬렉션 구멍의 보유·해금 초상은 `CdnThumbSlot.profileAvatar` `_150`.
  - **프로필 링** (`UserProfileAvatar` / `UserProfileRing`): 링은 하나만. 구독이면 구독 그라데이션(`#80D7CF→#8A38F5`). 비구독 캐릭터면 같은 두께의 등급 그라데이션. 그 외 무료(`#80D7CF→#43716D`). 두께는 외경의 4%(100 → 4). 포디움 1위 금링·2·3위 비구독 포디움 링·Ranking Reward Claim 전용 링은 유지하고, 그 **안쪽**만 구독 링 / 등급 링(두께 5) / 없음. GNB는 흰 테두리만. Neighbors는 등급 링만(두께 3, 구독 무관). Unboxing은 등급 링만(두께 10, 구독 무관). 최초 프로필 캐러셀은 테두리 없음.
  - **배경**(Overview 히어로·Information·Opening/Playing `RoleplayOverviewBackdrop`): 원본. 메모리에 원본 있으면 즉시 원본, 없으면 `_300` 메모리 히트만 placeholder로 먼저 노출 후 원본 도착 즉시 교체. `_300` 추가 GET 없음.

## 7. 스크린
상세: `CONTEXT_SCREEN.md`. 스크린 작업 시 그쪽도 갱신.

- Friends 공유: 두 탭 하단 흰 알약 `friendsShareLink`. Share Sheet 본문은 `friendsShareBody`와 `AppConfig.sharePageUrl`(dev `https://dev-sudatalk.kr/public/share`, 그 외 `https://sudatalk.kr/public/share`). suda-web 점프. 설치 앱을 바로 열지는 않음

- 동의(`SUDA_AGREEMENT`): Login 위 레이어(약관 → 개인정보 → 구분선 → Agree All). 완료 시 `POST /v1/users/agreement` + GA4 `sign_up`(prd) + Meta Completed Registration(prd) → `LANGUAGE_TAG` 없으면 **1회** `FirstAppLanguageScreen` → 성공 시 `PUT /v1/users/language-tag`(실패면 토스트 후 유지) → `ENGLISH_LEVEL` 없으면 **1회** `FirstCefrLevelScreen`(온보딩 미완료일 때) → Confirm `PUT /v1/users/language-level`(실패여도 다음) → `ONBOARDING_PROFILE_IMAGE!=Y`면 `FirstProfileImageScreen` → Continue `PUT /v1/users/profile-img` `{type:DEFAULT,value:"1"…"4"}`(실패여도 다음) → `ONBOARDING_USERNAME!=Y`면 `FirstUsernameScreen` → `PUT /v1/users?name=` 성공 시 `skipOnboardingTutorialYn=Y`면 홈, 아니면 `ONBOARDING_TUTORIAL!=Y`면 `TutorialIntroScreen` → Start(마이크) → Tutorial Roleplay(장면 문구 후 대화) → Skip 확정 시 onboarding-tutorial `Y` → Home(실패는 `requestFailed` 토스트 후 유지). 레이어 닫기(미동의)는 토큰 삭제·비로그인. 로케일 계약은 `CONTEXT_LOCALE.md`
- 온보딩 meta: `ONBOARDING_PROFILE_IMAGE` / `ONBOARDING_USERNAME` / `ONBOARDING_TUTORIAL`는 단계 완료. `ONBOARDING_TUTORIAL_SHOWN`은 Intro 노출 기록(화면 분기 아님). `Y`만 완료, 키 없음·`N`은 미완료. 가입 시 시딩 없음. 앱 `_assignEntryFlags`는 완료 키 `!= Y`면 해당 화면. `TutorialIntroScreen.onboardingEnabled == true`라 앞 단계가 끝나면 Intro(`false`면 이름 저장 후 홈). Intro가 뜨면(preview 제외) `POST /v1/users/onboarding-tutorial-shown`(best-effort). 진행 단계는 `POST /v1/users/onboarding-tutorial-progress?step=`(preview 제외, best-effort, 화면 분기 아님). 완료 시 `POST /v1/users/onboarding-profile-image` / `onboarding-username` / `onboarding-tutorial`(best-effort) + `_user`에 `Y`. 재실행은 미완료 단계부터(`ENGLISH_LEVEL` 없으면 CEFR, 온보딩 미완료일 때만)
- 가입 이름: Google은 서버가 `given_name` 사용, Apple은 앱이 given name만 `fullName`으로 전송(`AuthService.signInWithApple`)
- Lab: Setting > Lab (`AppConfig.isDev` · `kDebugMode`). **prd release 미노출**. 첫 화면은 Onboarding·Roleplay·Monetization·Ranking·Feedback·Style 행이고, 구분선 아래 Account. 미리보기는 행으로 열고, 민트 버튼은 Account의 Remove MetaInfo만. Account에 `TARGET_LANGUAGE` 드롭다운(EN/KO). 없거나 EN/KO가 아니면 표시만 EN이고, 고르기 전에는 저장하지 않는다. 변경은 `PUT /v1/users/target-language`. Tutorial 미리보기: 21 locale 선택 후 Open Tutorial (`RoleplayTutorialScreen(preview: true)`). **Open First CEFR Level** / **Open First Profile Image**. **Play Ranking Bump (on screen|sticky)**: `Ranking(rankBumpPreview: RankBumpPreview.onScreen|sticky)` 목데이터 COLLECT. 0.5초 as-is 후 등수·Like를 1초에 함께 보간. 그 사이 숫자는 bold로 커졌다 작아지며 짧게 세 번 진동. on screen은 9→4로 보이는 행이 이동하고, sticky는 24→18로 고정 행만 올라간다. **Open Ranking Announce Preview**: `Ranking(forceAnnouncePhase: true)`로 ANNOUNCE UI만 재현(실데이터 로드). **Open Ranking Reward Claim Preview (1st|2nd|3rd)**: `Ranking(forceRankingRewardClaimPreview: true, forceRankingRewardClaimPlace: 1|2|3)` — GNB 위 Ranking Reward Claim 패널. **Open Reward Unboxing**: `CharacterRewardClaimDto.labUnboxingPreviewItems()` 3건(초상은 `/rps2/characters/u8vgiy.png` 반복) + `RewardUnboxing.preload`/`push`
- Lab: Setting > Lab (`AppConfig.isDev` · `kDebugMode`). **prd release 미노출**. 첫 화면은 Onboarding·Roleplay·Monetization·Ranking·Feedback·Style 행이고, 구분선 아래 Account. 미리보기는 행으로 열고, 민트 버튼은 Account의 Remove MetaInfo만. Account에 `TARGET_LANGUAGE` 드롭다운(EN/KO). 없거나 EN/KO가 아니면 표시만 EN이고, 고르기 전에는 저장하지 않는다. 변경은 `PUT /v1/users/target-language`. Tutorial 미리보기: 21 locale 선택 후 Open Tutorial (`RoleplayTutorialScreen(preview: true)`). **Open Tutorial Intro** (`preview`, Intro → Tutorial Roleplay 끝까지) / **Open First CEFR Level** / **Open First Profile Image**. **Play Ranking Bump (on screen|sticky)**: `Ranking(rankBumpPreview: RankBumpPreview.onScreen|sticky)` 목데이터 COLLECT. 0.5초 as-is 후 등수·Like를 1초에 함께 보간. 그 사이 숫자는 bold로 커졌다 작아지며 짧게 세 번 진동. on screen은 9→4로 보이는 행이 이동하고, sticky는 24→18로 고정 행만 올라간다. **Open Ranking Announce Preview**: `Ranking(forceAnnouncePhase: true)`로 ANNOUNCE UI만 재현(실데이터 로드). **Open Ranking Reward Claim Preview (1st|2nd|3rd)**: `Ranking(forceRankingRewardClaimPreview: true, forceRankingRewardClaimPlace: 1|2|3)` — GNB 위 Ranking Reward Claim 패널. **Open Reward Unboxing**: `CharacterRewardClaimDto.labUnboxingPreviewItems()` 3건(초상은 `/rps2/characters/u8vgiy.png` 반복) + `RewardUnboxing.preload`/`push`. **Play Ribbon Burst**: `RibbonBurstEffect` 오버레이 재현. **Remove MetaInfo**: `POST /v1/users/meta/clear` 성공 시 설정 로그아웃과 같이 서버 logout·로컬 토큰 삭제·`onSignOut`. 실패는 토스트 후 유지. 서버는 `local`·`dev`만 수행
- Ranking 카운트다운 (`ranking.dart`/`Ranking`): ≥48h 일 / 24h~48h 1일 / 1h~24h 시 / 1h 미만 분. l10n `rankCountdownDays|Hours|Minutes`(en: `1 day`·`N days left`·`N min`). 시계+문구 색 `#FFFFFF` ~70% 알파
- Ranking `?` Top 3 Rewards (`top_3_rewards_popup.dart`/`DefaultPopup`): title↔desc 사이 `#D9D9D9` 20% 1px 선. 1~3위 **glassy 카드 3개 세로**(white fill~10%·border~24%·radius 20). 카드 내부: **좌** place `headlineSmall` 흰 Bold20(intrinsic·보상 블록 대비 세로 중앙) **|** 세로 1px `#D9D9D9` 20% **|** **우** 보상 행 세로(아이콘 `medal_1st|2st|3st`·`like_at_result`·`reward_box` + `bodyMedium` 흰 Italic16). Okay `expandPrimaryButtons`
- Ranking Reward Claim (`ranking_reward_claim.dart`/`RankingRewardClaimPanel`): 1~3등 미수령 UI. Dialog 아님 — 랭킹 Scaffold 위 **풀스크린 레이어**(GNB 유지). **배경·sunburst는 GNB 뒤까지**(글래시), 콘텐츠(Claim 버튼)는 GNB+safe inset. 등장은 **DefaultPopup과 동일 계열**(dim `#000@40%` + 페이드 + 중앙 스케일 0.9→1, ~150ms). **자동 노출:** ANNOUNCE는 `/entries/me` 1~3위이면 `GET /v1/rank/character-rewards/claimable?periodId=` → 200이고 id 1개 이상이면 해당 등수로 패널. COLLECT는 `GET /v1/rank/character-rewards/pending`이 place·weeklyLike·id를 주면 같은 패널을 진행 중 랭킹 위에 덮는다. 등수·Like는 직전 시즌, 아바타는 내 프로필, 구독 링은 이번 시즌 `/entries/me`의 `subscribedYn`(없으면 `N`). 실패·빈 응답·periodId없음·Lab `forceAnnouncePhase`만(실phase 아님)은 미노출. Lab `forceRankingRewardClaimPreview`+`forceRankingRewardClaimPlace`는 이 게이트와 무관(Claim 시 id 없으면 Lab 목데이터로 Unboxing). Claim 버튼: `POST /v1/rank/character-rewards/claim` body=`List<Long>`(claimable ids). POST·Unboxing CDN 원본 프리로드 동안 버튼 스피너·동기 플래그로 따닥 무시. 200 + 1개 이상이면 `FullScreenTransition.fade`로 `RewardUnboxing`을 **먼저 덮은 뒤** fade 완료 후 Ranking Reward Claim 레이어 제거(랭킹 본문 플래시 방지). 200 `[]`는 레이어만 닫음. 실패는 `rankingRewardClaimError` 토스트·레이어 유지. like는 응답에 없음(등수당 1회 서버 지급). 1등 배경 `#FF00A6`→35%`#8A38F5`→`#80D7CF` / 2등 `#FF00A6`→`#8A38F5` / 3등 `#0CABA8` 단색. sunburst `ProceduralSunburstOverlay`(`SunburstFocal.bottomCenter`, 회전 pivot도 `Alignment.bottomCenter`·Unboxing과 동일 wedge·48s/64s·opacity 0.55). 2·3등 보더 흰→`#0D7F7D`(`rankingRewardClaimRunnerUp`). 워터마크 서수 숫자80+접미사50. Rewards 카드 폭 0.75, 3등 fill만 `BlendMode.overlay`. Like pill `#043B3A@90%`. `avatarScale=s*1.85`. l10n `rankingRewardClaim*`+`rankTop3*`
- Reward Unboxing (`lib/screens/reward/reward_unboxing.dart`/`RewardUnboxing`): 캐릭터 보상 언박싱 **Full Screen**(GNB 없음). fade 200ms. `List<CharacterRewardClaimDto>` n건을 차례로 3단계(선정→탭→확정→해금). 진입 전 `RewardUnboxing.preload`는 큰 캐릭터 CDN 원본과 컬렉션 `_150`. DTO에 `characterName`. 원형 테두리 공용 `CharacterRarityFrame`(NORMAL `#71A431→#2B3E13` / RARE `#009DFF→#0CABA8` / EPIC `#DF3FF8→#51218F`, border 10). **선정:** 배경 `#FF00A6→#8A38F5→#FF00A6`, `ProceduralSunburstOverlay`(`SunburstFocal.center`; 흰 10%/20% wedge·opacity 0.55·48s/64s), `reward_box.png` 폭 55% 주기 떨림+약진동, 화면 75% 높이 `rewardUnboxingTapToOpen`. **탭 후 1.5s:** 검정 마스크·안내 숨김·진동 가속 → rarity 닫힌 박스 fade(`reward_box_{normal|rare|epic}.png`) + 배경(NORMAL `#80D7CF` / RARE `#9A30EA@80%→#80D7CF→#8A38F5` / EPIC 최상·최하 `#FF00A6@20%`, 25% `#9A30EA@87%`, 중앙 `#80D7CF`, 75% `#8A38F5`) + 강진동. **확정+1s:** opened 박스(에셋 비율×`_openedDisplayScale` 1.10, 닫힌 슬롯 중앙 정렬)+강진동 2회+캐릭터 CDN 원본이 박스에서 폭 50%로 확대·최종 중심 Y=(legacy `height×0.25` + opened-뚜껑 기준 Y)/2(opened를 가림). **확정+500ms:** 상단 카피(캐릭터 상단~safe 구간 하단 정렬·gap12; `newCharacterYn==Y`만 `rewardUnboxingNewCharacter` / `rewardUnboxingYouGot({characterName})`, 그림자 `Offset(0,4)` blur4 `#000@25%`). 등급 알약은 캐릭터 원과 함께 이동하며 우상단에 걸침(흰 w700 `Normal|Rare|Epic`, 글자·패딩은 원 지름 비례, 배경 NORMAL `#71A431` / RARE `#00D0FF` / EPIC `#DF3FF8`, 흰 테두리 원 지름 1.2%). 앵커는 원 45° 림이고, 알약 폭 32%·높이 68% 지점을 그 림에 고정. ·컬렉션 구멍(`rpImgPaths` 순서, 3 미만이면 3, 4칸부터 가로 스크롤, 지름 56·간격 12, 열린 상자 하단에 24px 겹침. 3칸 이하는 가운데, 4칸부터는 왼쪽 끝에서 시작). 빈 칸 `#A3570B3C`+`lock.png`(등급색). 보유는 `ownedImgPaths`(이번 수령 직전)를 같은 path면 왼쪽부터 횟수만큼 소진해 `_150`. 해금은 `characterImgPath`가 아직 소진되지 않은 첫 칸. 확정+500ms 페이드인 후, reveal이 끝나고 그 칸이 화면 밖이면 400ms로 중심을 행 중앙에 슬라이드, 이어서 자물쇠 200ms 퇴장·초상 420ms(0.72→1.06→1.0). 소진할 칸이 없으면 보유만. 비마지막 `Open Next Box`(Claim과 동일 흰 필, 영어만)·마지막 `Set as Profile`+아래 `View Character`(동일 흰 필). current==보정total이면 `secret_unlocked.png`(폭 40%, 캐릭터·opened 사이·초기(우단=중앙선)와 중앙 보정의 중간, 컬렉션 해금이 끝난 뒤 `_secretController` 400ms fade). Set as Profile: `PUT /v1/users/profile-img` `{type:NORMAL|RARE|EPIC,value:characterImgPath}` 후 `GET /v1/users`로 `_user` 갱신(`MainUserSync`)·프로필 탭 전환·Unboxing pop. API 실패여도 이동. View Character 무동작. 마지막 해금 완료 후 좌상단 `close.svg`. 시스템 백도 그때만. Profile Progress 레벨업 선물은 `POST /v1/users/character-rewards/claim` 후 진입.

- Ranking ANNOUNCE phase: 결과 화면 전용 구성 — 타이틀(`rankAnnounceTitle`, Outer Shadow `Offset(0,4)` blur4 `#000000` 25%) + 1~3 포디움 + **You Rank/Like 배지**(포디움 아래 공백 후, 포디움 레이아웃 무변경; 외곽 208×71×`groupScale1.35` rx15 white `softLight`·내부 y12~56 세로 중앙, pill 배경만 `#D9D9D9` rx14 `softLight`·숫자/라벨/아이콘은 순백 일반 합성, `like_at_result.png`; l10n `rankAnnounceYou|Rank|Like`) + **Next Ranking**(배지 아래 gap75; 타이틀 Bold32 white softLight 폭268 `rankAnnounceNextStartsIn` 자연 wrap + 카운트다운 Bold20 순백 `HH:MM:SS`; 남은시간=`nextCollectStartsAt`??`phaseEndsAt`−`serverNow`, ANNOUNCE/Lab은 1초 tick·COLLECT 헤더는 기존 30초) + 배경 장식(`sunburst_pattern.png` 440좌표 left=-255,top=-3,949×949, PNG 알파~14% + `BlendMode.softLight` — 레이어 opacity 이중 적용 금지 → `confetti.png` left=-15,top=12,453×185). 타이틀·포디움 블록 Y+64(내부 간격·크기 유지). 도움말·카운트다운·4위+리스트·sticky·미참여 오버레이는 ANNOUNCE에 없음(COLLECT 전용). Lab `forceAnnouncePhase`는 동일 ANNOUNCE UI 경로. s=contentWidth/440
- Ranking 탭 복귀·리로드 시 리스트 스크롤은 항상 맨 위(4위부터). sticky/미참여는 **COLLECT만** — `GET /v1/rank/entries/me?snapshotMinute=`(필수, 동일 스냅샷). **ANNOUNCE에는 sticky·미참여 절대 없음**(`!_isAnnouncePhase` + 발표 분기는 포디움만). sticky는 11위+·자기 행이 **GNB 위 가시 뷰포트보다 아래**일 때만. 고정 행 탭: 내 순위가 이미 이어진 목록이거나 바로 다음 페이지면 그 페이지(중앙에 둘 여유가 없으면 그 다음 1페이지)를 붙여 한 번 스크롤해 가시 영역 중앙에 둔다. 더 멀면 같은 `snapshotMinute`로 내 페이지와 앞·뒤 각 1페이지만 받아 목록을 그 구간으로 바꾸고, 앞 페이지 맨 위에서 내 행까지 빠르게 한 번 스크롤한다. 이후 위 스크롤은 이전 페이지를 center 기준으로 prepend, 아래는 append. 자기 행이 보이거나 **위로** 지나면 숨김. 화면 밖이면 builder가 행을 버려 키 없음 → 슬롯 유지(below로 리셋 금지, append 때 sticky 재점등 방지). 토글은 fade 150ms, 탭 복귀·첫 페인트는 즉시. 리스트는 Home과 같이 GNB 뒤까지(글래시). sticky는 GNB에 바로 붙임(행 하단 margin 2 유지). 마지막 행은 `ListView` bottom inset=`GnbBar.contentHeight`(항상, 마지막 페이지 전용 아님). 페이드 중 `IgnorePointer`. live ripple 없음. 재진입 UI 유지. period+entries 병렬 후 /me. COLLECT에서 롤플레이 finish 세션 Like(`history.likePoint`)가 스냅샷 캡처(공개 분−1분)보다 늦으면 내 `weeklyLike`만 더한다. 그 점수로 등수를 확신할 때(1위부터 연속으로 로드된 구간에 내가 있고, 새 점수가 구간 최저보다 큼)만 내 행을 다시 넣는다. 스냅샷에 내가 없으면 같은 세션 Like를 주간 Like로 보고, 보드가 3페이지 이하면 전체를, 더 길면 마지막 3페이지만 등수 계산용으로 읽는다(보이는 목록에는 붙이지 않음). 그 창이 1위부터거나 내 점수가 창 맨 위보다 낮으면 하단 고정 행만 보여주고, 그 행을 탭해도 목록은 옮기지 않는다. 창 위로 올라가는 점수는 참여 독려를 유지한다. 등수가 오르면 1초 동안 등수·Like를 함께 보간한다. 그 사이 숫자는 bold로 커졌다 작아지며 짧게 세 번 진동한다. 내 행이 리스트에 보이면(4~10위는 항상) 그 행과 앞지른 행이 행 높이만큼 이동한 뒤 순서를 확정한다. 화면 밖이면 목록은 움직이지 않는다. 이미 재생한 세션·ANNOUNCE·스냅샷에 포함된 세션은 애니 없이 스냅샷 그대로다.
- Ranking 포디움 1~3위: Figma 440 기준 가로 스케일. COLLECT에서 4위+가 화면을 넘을 때만, 위로 스와이프(아래 순위를 더 보는 방향)한 거리만큼 포디움이 타이머 아래 3칸(좌2·중1·우3. 등수·아바타·레벨·이름 말줄임·Like, 1위 왕관, 빈 자리는 —)까지 줄고 목록이 그만큼 위로 넓어진다. 축소 링은 4위+와 같다(2px, 구독/무료). 등수는 `headlineSmall` 흰 20%, 숫자 우하단이 그 아바타 왼쪽 가운데에 붙고 아바타 뒤에 가려질 수 있다. 축소 띠 배경 `#411B7C` 79% 전체 폭. 4위가 맨 위인 확대/축소는 드래그를 그대로 먹고 끝 반발 없다. 다 줄면 목록만 스크롤. 목록을 올리다 4위에 닿아 손을 떼면 280ms로 다시 커진다. 목록 중간에서는 펼치지 않는다. 넘치지 않으면 접지 않는다. 탭 복귀·리로드는 펼친 채 맨 위. 이미지·이름 탭은 큰 포디움과 같다. ANNOUNCE는 접힘 없음. 1위 `ranking_1st_crown`+흰→금 링(유지). 2·3위 구독은 구독 링만, 비구독은 포디움 링(흰→`#0CABA8`) 유지. 전용 링 안쪽은 구독 링 / 등급 링 / 없음. 리스트 4위+는 프로필과 같은 단일 링. 순위 칸(28)과 아바타 사이 10. 이름 Bold 14는 슬롯에 들어가면 자기 너비, 넘치면 그 폭에서 마키(배율·상속 letterSpacing 반영). 구독 뱃지는 이름 뒤. 좋아요 Regular 14·아이콘 14×14. 3위가 2위보다 살짝 아래(Y 212>204). 레벨 뱃지 `#0CABA8` 30

롤플레이 상세: `CONTEXT_ROLEPLAY_S2.md`. Playing 상황 로그: `POST /rps2/sessions/{id}/event-logs` (`event`, `clientOccurredAt` epoch ms). 실패 무시.

## 7-2. IAP (현행)

에너지 팝업 INAPP 3종 + Enable Notifications(비IAP) + Paywall Premium 월/연. `IapPurchaseService`. Lab Query/Buy 콘솔 없음. 상품 카드 제목(`energy_purchase_section.dart`): 무제한·용량은 우상단 가격(pt 무제한은 취소선 `R$5,99` 포함) 실측 폭만큼 제목 줄 `end`만 비움. 넘치면 그 폭에서 마키하고, 판정은 표시와 같은 `textScaler`. 설명·알림 카드 제목은 전체 폭.

| 구분 | AOS productId | iOS productId | basePlanId (stat) | 진입 |
|------|---------------|---------------|-------------------|------|
| INAPP | `unlimited_energy_10_minute` | 동일 | consumable | 에너지 팝업 |
| INAPP | `energy_capacity_6` / `energy_capacity_7` | 동일 | — | 팝업 미노출(SUDA-1252, detail 플래그 N). 상품·verify 유지 |
| 비IAP | `enable_push_free_charge` | 동일 | — | 팝업 미노출(SUDA-1252, detail 플래그 N). Setting 알림 동의 경로는 별개 |
| SUBS | `subscription_premium` | `premium_monthly` / `premium_yearly` (그룹 `22321554`, level 1) | `bp-premium-monthly` / `bp-premium-yearly` | Paywall |

- Billing 키는 **productId만** (`po-…` 아님). ID는 앱 하드코딩
- verify `POST /v1/purchases/verify`. AOS body 변경 없음 `{ purchaseToken, productId, offerSessionId?, paywallSessionId?, basePlanId? }`. iOS만 `platform:"IOS"` + StoreKit 2 JWS 전체(`serverVerificationData`). 구독 iOS `productId`는 ASC ID. `basePlanId`는 클라가 `bp-premium-*`로 매핑(**stat 전용**, entitlement는 Apple JWS/ASSN)
- 응답 `{ successYn, pendingYn, finishYn }`. AOS는 `finishYn` 무시(consume/ack 서버). **iOS는 `finishYn=Y`만** `completePurchase`. Play `PurchaseStatus.pending` 또는 verify `pendingYn=Y`는 **실패가 아님**: overlay 종료 + `energyPurchasePendingApproval` 토스트 + **현재 화면 유지**. unfinished/pending인 **같은 productId**만 재구매 disable(전면 UI·다른 상품은 열림). 이후 purchased는 orphan verify. 지급은 웹훅+다음 energy refresh.
- Restore/Change Plan verify: `offerSessionId`/`paywallSessionId` 없음. Restore는 트랜잭션당 1회, **소모품 호출 금지**. 미finish 재시도: iOS는 다음 `purchaseStream`(StoreKit 재전달) + 같은 verify. **AOS는 `purchaseStream` + `queryPastPurchases`**. **앱 기동 즉시** `ensureListening`(Home 대기 없음). 토큰 없으면 unfinished queue, overlay 없음. JWT 세션 복원은 queue를 verify. **신규 로그인**의 pre-login unfinished는 iOS `appAccountToken` 미전송이라 현재 계정에 붙이지 않음(finish 안 함). AOS는 `obfuscatedAccountId`가 현재 userId 해시와 같을 때만 verify. 서버 idempotency는 **transactionId 단위**(originalTransactionId는 구독 chain 식별, renewal 중복 처리 금지). Home `ensureListening`은 idempotent. `purchaseToken`당 verify 1회.
- GA4(prd만): verify HTTP가 성공하고 `pendingYn`이 아닐 때만. 단건 `purchase`, 구독 `subscribe`(`value`=구매 시작 시 스토어 `rawPrice`, 이탈 후 완료는 `IapPriceCache` meta, 가격 없으면 미전송, `currency`, `transaction_id`=`purchaseID`, 구독은 `base_plan_id`). Restore·Change Plan·이미 verify한 토큰·승인 대기는 미전송. `purchaseID`는 기기 저장(최근 200). iOS 구독 갱신은 다음 실행의 unfinished verify에 포함. AOS 갱신은 서버 ack 후면 미포함. AOS 구독은 base plan을 메모리에서 못 찾으면 월/연 가격을 추측하지 않고 미전송. 환불·과거 결제 소급 없음.
- Meta(prd만, App ID `1264040849127418`): SDK 자동 시작·자동 결제 수집은 끔. prd에서만 초기화하고, 이미 떠 있는 실행도 `fb_mobile_activate_app`을 바로 flush한다. 가입은 약관 동의 성공 직후 Completed Registration. 구매는 GA4와 같은 조건. 단건 Purchase, 구독 Subscribe(`purchaseID` 별도 저장, 최근 200). iOS 추적 허용 창은 띄우지 않음. AOS 갱신은 앱이 보지 않음.
- Paywall impression: mount `POST /v1/impressions/subscriptions` `{screen}` → sessionId. CTA `PUT` `{paywallSessionId, basePlanId}`. Lab skip. Restore/Change Plan은 `store_purchase_completed` 집계 안 함. Speech Feedback 잠금 Paywall screen: `speech_feedback_rp_result`(RP Result)·`speech_feedback_history`(Profile History)·`speech_feedback_view_chat`(View Chat). Result 마지막 에피소드·시스템 뒤로가기·X(`feedbackLockedYn=='Y'`)는 Result 위 `rp_result_got_it` 후 Overview. 다음 에피소드 버튼의 잠금도 Result 위 같은 screen이고, 화면을 덮으면 그 아래에서 다음 에피소드로 교체(닫기·구독 모두). Overview는 이 페이월을 띄우지 않는다. 과거 `speech_feedback`는 레거시 집계만.
- Change Plan: 월간 구독자만 (`subscriptionBasePlanId==bp-premium-monthly`) → 연간. AOS `ReplacementMode.withoutProration`. iOS 같은 그룹 `premium_yearly` 구매(다음 renewal crossgrade). verify 직후 simple은 계속 monthly
- Restore UI: **Paywall 하단 링크 + Setting Account 다음 행, iOS만**. 에너지 팝업에는 없음
- 에너지 팝업 구매 성공: 해당 슬롯 1초 숨김 애니 후 `GET energy/detail` refetch. **AOS resume grace 최대 10s**(Play 시트 dismiss). 매칭 스트림이 오면 즉시 종료(purchased→verify, pending→승인대기 토스트). 만료 시 `queryPastPurchases`로 purchased/pending 회수, 없으면 `storeDismissed`. **iOS overlay:** 상품 조회·verify만 전면 스피너. **StoreKit 시트 구간 스피너 없음**(buy 직전 `storeSheet`). resume 후 15s UI watchdog은 overlay만 해제(`processing`), 트랜잭션은 취소하지 않음. verify HTTP timeout은 failure가 아니라 `processing` + retry/orphan, **finish 안 함**. 늦은 성공은 화면이 바뀌어도 토스트(`iapPurchaseCompleted`) 또는 Paywall Completed 최소 1회. **AOS는 Play 시트 뒤 스피너 유지.** AOS도 미ack/미consume orphan verify. iOS orphan/simple bus가 와도 팝업은 detail을 다시 받아 같은 애니로 슬롯을 가림. Paywall/에너지 팝업 dispose `abandonPendingPurchase`는 UI Future만 닫고, 스토어 런치 이후 inFlight는 유지. 이후 콜백은 세션을 이어받아 orphan verify.
- Speech Feedback: 접힘 카드 grade는 lock과 무관(`Y`여도 grade만). Result는 `feedbackLockedYn=='Y'` → Paywall. Profile History의 잠긴 탭만 `GET /v1/users/subscription`(`subscribedYn`, 에너지 정산 없음). Y면 토스트 `speechFeedbackUnavailable` 후 접힘 유지. N·실패·예외는 Paywall. 구독 성공 시 history 재조회에만 `?reason=subscription`. `'N'` → feedback TTS 준비 후 펼침+재생(실패 시 펼침만). 접기는 잠금 검사 없음. 상세 `CONTEXT_ROLEPLAY_S2.md`
- **제약:** 상품은 prd 패키지 `kr.sudatalk.app`. verify `packageName`은 ENV 고정 → **산 패키지 = API ENV**. 스토어본↔유선본 상호 업데이트 불가. iOS IAP 테스트는 **prd + TestFlight**
- `appAccountToken` 안 보냄. 로그인 전 unfinished를 신규 로그인 계정에 자동 귀속하지 않음. ASSN V2 `POST /v1/billing/webhook` (반영 배치 약 2분)

## 8. 스타일
사실 기준: `CONTEXT_STYLE.md`. UI 수정 시 그쪽도 갱신. 테마: `lib/theme/app_theme.dart`.

- **DefaultPopup** `lib/widgets/default_popup.dart` — 점진 마이그레이션. 라벨 하드코딩 금지
- 사용자 표시 기본 텍스트는 **영어**. 언어별 동적 문구만 예외
- **RTL 크롬:** `ar` 등에서 헤더 leading/trailing은 `PositionedDirectional`·`AlignmentDirectional`·`TextAlign.start`. 학습 영어(미션·힌트·채팅)와 마이크 드래그 취소(물리 왼쪽)는 LTR/좌표 유지. 진행 바 fill·장식 절대좌표는 미러하지 않음.

## 9. 스플래시·Login
네이티브 스플래시 `#121212` + 중앙 스틸(`splash_still_260513.png`, 논리 165×36). **AOS** `launch_background.xml` gravity center. **iOS** `LaunchScreen` `LaunchImage` contentMode center(밀도 @1x/@2x/@3x = AOS mdpi/xhdpi/xxhdpi). `FlutterNativeSplash.preserve` → JWT 후 remove. Login은 동일 스틸에서 페이드/로고 이동/포스터 마키(상세 `CONTEXT_SCREEN.md` Login). CustomSplash·LoadingScreen 없음. 로그아웃 → 곧장 Login.

## 10. 푸시
`firebase_messaging`. Home `initState`에서 `POST /v1/users/push-token` (`deviceType` ANDROID|IOS, `pushToken`만. 언어는 보내지 않음. 실패 무시). 앱 언어는 `LANGUAGE_TAG` (`CONTEXT_LOCALE.md`).
- AOS: FCM 토큰 없으면 호출 안 함.
- iOS: APNs 대기 **최대 3초**. 알림 거부·APNs/FCM 실패여도 `pushToken=""`만 보냄. 이후 토큰이 생기면 같은 API로 재등록.

클릭 `appPath`: 비로그인·동의 전은 `PendingAppPathService`. 경로 표·규칙은 `CONTEXT_SCREEN.md` appPath.

## 10-1. FPM
dev·prd만 ON. `PerfMonitoringService` + `SudaHttpClient` `HttpMetric`(query 제외). iOS 네이티브 연동은 추후.

커스텀 트레이스: `home_load`, `series_overview_load`, `roleplay_session_start`, `roleplay_screen_ready`, `roleplay_turn_total`, `audio_upload`, `feedback_screen_ready`, `purchase_before_token`, `purchase_after_token`.

**URL 패턴 목록·추가 절차:** `CONTEXT_FPM_CUSTOM_URL.md`.

## 11. 코드 습관
- 폰트: 가변 `ChironHeiHK` / `ChironGoRoundTC`. APK는 `latn` 팩만. 나머지 locale 팩은 CDN → documents `fonts/v1/` (`FontPackService`). AOS TTF `noCompress` 유지. 스플래시 해제는 JWT. 상세 `CONTEXT_STYLE.md`.
- 로그: `debugPrint('[DEBUG] …')` (`print` 금지)
- 토스트: `lib/utils/default_toast.dart`
- 서버 마크다운 `***`/`**`/`*`: `lib/utils/default_markdown.dart` (Ending content, 공지, 알림함, Opening briefing)
- Like 진행 오버레이: `EffectOverlayService` + `LikeProgressEffect` (`lib/effects/like_progress_effect.dart`). 동시 1개. 앵커 `EffectAnchorId.energyBadge`. 레벨업 시(`Lv.` +1) 라벨 320ms 바운스(1.0→1.35→0.94→1.0)
- 리본 폭죽 오버레이: `RibbonBurstEffect` (`lib/effects/ribbon_burst_effect.dart`) — 화면 중앙 3D 직사각형 리본 burst. 딤·입력 가로채기 없음. Ranking Reward Claim 보조 연출(예정). Lab `Play Ribbon Burst`

## 12. 이력
`.docs/CONTEXT_HISTORY.md` (오래된 것: `CONTEXT_HISTORY_ARCHIVE.md`)
