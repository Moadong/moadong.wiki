> 작성일: 2026-10-17 | 상태: Accepted<br/>
  결정일자: 2026-10-16

관련: [ADR‐012: 앱 화면은 하나의 웹뷰 셸이 그린다](https://github.com/Moadong/moadong/wiki/ADR%E2%80%90012:-%EC%95%B1-%ED%99%94%EB%A9%B4%EC%9D%80-%ED%95%98%EB%82%98%EC%9D%98-%EC%9B%B9%EB%B7%B0-%EC%85%B8%EC%9D%B4-%EA%B7%B8%EB%A6%B0%EB%8B%A4) · RN [#47](https://github.com/Moadong/moadong-react-native/pull/47) (수정), [#48](https://github.com/Moadong/moadong-react-native/pull/48) (1.7.3 bump), [#49](https://github.com/Moadong/moadong-react-native/pull/49) (release)

> 요약
> - 문제: iOS 27 기기에서 앱 1.7.2가 열리지 않았습니다. 앱 코드는 그대로였는데, Xcode Cloud가 Xcode 27로 빌드하면서 iOS 27 SDK의 "UIScene 생명주기 필수" 규칙이 적용됐기 때문입니다. 앱은 AppDelegate 하나로 창을 띄우는 예전 방식이었습니다.
> - 결정: SceneDelegate를 얇은 어댑터로 추가해 UIScene 생명주기로 전환합니다. 창은 AppDelegate가 만든 것을 그대로 쓰고, Scene으로 들어온 URL은 AppDelegate의 기존 메서드로 넘깁니다. URL 처리 로직은 AppDelegate 한 곳에만 둡니다.
> - 결과: 1.7.3(빌드 23)이 iOS 27 실기기에서 홈·동아리 상세까지 열립니다. 같은 기기에서 1.7.2(빌드 22)는 열리지 않는 것을 재현했습니다. 딥링크는 앱이 켜진 상태와 꺼진 상태 모두 기존과 같이 동작합니다(iOS 26.2 시뮬레이터).

## 왜 이 결정이 필요했나요?

### iOS 27 기기에서만 앱이 열리지 않았습니다

| 기기 | 1.7.2 (빌드 22) | 1.7.3 (빌드 23) |
|---|---|---|
| iOS 26.6.1 | 열림 | 열림 |
| iOS 27 베타 | **열리지 않음** | 열림 (홈, 동아리 상세) |

iOS 26.6.1 기기에서 같은 TestFlight 빌드 22를 실행하면 크래시 로그 없이 정상 동작했습니다(`devicectl`로 실행 후 12초 이상 프로세스 생존, 앱 크래시 로그 0건). 팀원 폰에서는 문제가 보이지 않았던 이유입니다.

### 바뀐 건 코드가 아니라 빌드 도구였습니다

빌드 22는 Xcode Cloud `prod` 워크플로에서 **Xcode 27 (27A266a)** 로 빌드됐습니다. Xcode 27로 빌드하면 앱이 iOS 27 SDK로 링크됩니다.

iOS 27 SDK로 링크된 앱은 실행할 때 UIKit이 `Info.plist`의 Scene 매니페스트(`UIApplicationSceneManifest`)를 검사합니다. 매니페스트가 없으면 `UIApplicationEvaluateRuntimeIssueForNoSceneLifecycleAdoption`에서 멈춥니다. iOS 26 런타임은 같은 빌드에 경고만 하고 실행을 허용합니다.

그래서 앱이 열리지 않는 건 세 조건이 모두 맞을 때뿐입니다.

| | 기기 iOS 26 | 기기 iOS 27 |
|---|---|---|
| iOS 26 SDK로 빌드 | 열림 | 열림¹ |
| iOS 27 SDK로 빌드, Scene 없음 (1.7.2) | 열림 | **열리지 않음** |
| iOS 27 SDK로 빌드, Scene 있음 (1.7.3) | 열림 | 열림 |

¹ 예전 SDK 빌드는 iOS 27이 호환 모드로 실행한다는 외부 자료를 근거로 했고, 직접 확인하지는 않았습니다.

### Scene으로 바꾸면 URL 경로가 끊깁니다

Scene 생명주기에서는 iOS가 AppDelegate의 `application(_:open:options:)`과 `application(_:continue:restorationHandler:)`를 더 이상 호출하지 않습니다. 매니페스트만 추가하면 앱은 열리지만 딥링크(`moadongapp://`)와 유니버설 링크(`www.moadong.com`)가 전부 무시됩니다.

<br />

## As-is: AppDelegate 하나로 창과 URL을 다룹니다 (1.7.2까지)

```
실행
iOS ──▶ AppDelegate.didFinishLaunching
          ├─ window = UIWindow(frame: UIScreen.main.bounds)   ← Scene 없이 만든 창
          └─ factory.startReactNative(in: window)

URL 진입 (딥링크·유니버설 링크)
iOS ──▶ AppDelegate.application(_:open:options:)
iOS ──▶ AppDelegate.application(_:continue:restorationHandler:)
          └─ firebaseauth 필터 → Expo 구독자(expo-linking, expo-router) → RCTLinkingManager
                                   └─ ExpoLinkingRegistry.initialURL ──▶ expo-router getLinkingURL()
```

- `Info.plist`에 `UIApplicationSceneManifest` 없음
- `SceneDelegate` 없음. Expo SDK 54의 `ExpoAppDelegate`에도 Scene 관련 구현이 없습니다

## To-be: Scene은 창을 붙이고 URL을 넘기기만 합니다 (1.7.3부터)

```
실행
iOS ──▶ AppDelegate.didFinishLaunching                               (변경 없음)
          ├─ window = UIWindow(frame: UIScreen.main.bounds)
          └─ factory.startReactNative(in: window)
iOS ──▶ SceneDelegate.scene(_:willConnectTo:options:)                (신규)
          ├─ appDelegate.window.windowScene = windowScene   ← 기존 창을 Scene에 붙임
          ├─ makeKeyAndVisible()
          └─ connectionOptions의 URL / userActivity ──┐  (앱이 꺼진 상태에서 링크로 열 때)
                                                       │
URL 진입 (앱 실행 중)                                  │
iOS ──▶ SceneDelegate.scene(_:openURLContexts:) ──────┤  (신규)
iOS ──▶ SceneDelegate.scene(_:continue:) ─────────────┤
                                                       ▼  위임
        AppDelegate.application(_:open:options:) / application(_:continue:...)   (변경 없음)
          └─ firebaseauth 필터 → Expo 구독자 → RCTLinkingManager                 (변경 없음)
```

| 파일 | 변경 |
|---|---|
| `ios/app/SceneDelegate.swift` | 신규. 상태 없는 어댑터 |
| `ios/app/Info.plist` | `UIApplicationSceneManifest` 추가. 단일 Scene, `$(PRODUCT_MODULE_NAME).SceneDelegate` |
| `ios/app.xcodeproj/project.pbxproj` | SceneDelegate를 앱 타깃에 등록 |
| `plugins/withIosPrebuildFixes.js`, `plugins/ios-prebuild-support/SceneDelegate.swift` | `expo prebuild --clean` 뒤에도 위 변경을 다시 만듭니다 |
| `ios/app/AppDelegate.swift` | 변경 없음 |

<br />

## 어떤 결정을 내렸나요?

**SceneDelegate를 얇은 어댑터로 두고, 창과 URL 처리는 AppDelegate의 것을 그대로 씁니다.**

- **URL 처리 로직은 AppDelegate 한 곳에만 둡니다.** Scene으로 들어온 URL(앱이 꺼진 상태의 `connectionOptions`, 실행 중의 Scene 콜백)을 모두 AppDelegate의 기존 메서드로 넘깁니다. firebaseauth 필터 → Expo 구독자 → RCTLinkingManager 순서가 그대로 유지되고, 같은 로직이 두 군데로 갈라지지 않습니다.
- **창을 새로 만들지 않습니다.** RNFB messaging과 expo-system-ui가 `UIApplication.shared.delegate.window`를 읽습니다. Scene 쪽에서 새 창을 만들면 이 코드들이 보는 창과 화면에 뜬 창이 달라집니다.
- **prebuild 플러그인에 같이 넣습니다.** `ios/`는 커밋돼 있어 Xcode Cloud가 그대로 빌드하지만, 누가 `expo prebuild --clean`을 돌려도 대응이 사라지지 않아야 합니다.

**다른 대안들:**
- ❌ **Xcode Cloud를 Xcode 26.x로 고정:** 강제 조건이 "iOS 27 SDK로 빌드"라서 당장은 통합니다. 하지만 Apple이 최신 SDK 빌드를 요구하는 시점에 다시 막히고, 문제를 미루기만 합니다.
- ❌ **Expo SDK 업그레이드:** 긴급 수정의 범위를 크게 넘습니다. 업그레이드하면 Scene이 지원되는지도 확인되지 않았습니다.
- ❌ **SceneDelegate에서 `RCTLinkingManager`를 직접 호출**(Stack Overflow 답변 방식): expo-linking 구독자를 건너뜁니다. 그러면 expo-router가 읽는 `ExpoLinkingRegistry.initialURL`이 비어서, **앱이 꺼진 상태에서 딥링크로 열면 홈으로 떨어집니다.**
- ⏸️ **SceneDelegate에서 `UIWindow(windowScene:)`로 창을 만들고 RN을 거기서 시작:** Apple 권장 구조에 더 가깝습니다. 하지만 RN 시작 시점, Scene 없이 실행되는 백그라운드 런치 분기, `delegate.window` 의존 코드까지 바꿔야 해서 긴급 수정으로는 위험합니다. iPhone Duo 대응 때 다시 봅니다(아래 "남은 일").

<br />

## 어떤 효과가 있나요?

**장점:**
- iOS 27에서 앱이 열립니다. 같은 기기에서 1.7.2(열리지 않음)와 1.7.3(열림)을 모두 재현했습니다.
- 기존 URL 처리 경로와 `delegate.window`에 기대는 코드는 손대지 않았습니다.

**단점:**
- Scene 없이 만든 창을 나중에 Scene에 붙이는 구조가 남습니다. Apple이 iPhone Duo 대응에서 바꾸라고 하는 `UIWindow(frame: UIScreen.main.bounds)`가 그대로 있습니다.
- `ios/app/SceneDelegate.swift`와 `plugins/ios-prebuild-support/SceneDelegate.swift`, 같은 파일이 두 벌입니다. `ios/app` 쪽만 고치면 다음 prebuild 때 덮어써집니다. 기존 support 파일들과 같은 패턴입니다.
- Scene 방식에서는 RN의 `Linking.getInitialURL()`이 앱이 꺼진 상태에서 들어온 URL을 받지 못합니다. URL이 `launchOptions`가 아니라 `connectionOptions`로 오기 때문입니다. 앱은 expo-router의 `getLinkingURL()`만 써서 지금은 영향이 없습니다. **초기 URL은 `getLinkingURL` 계열로만 읽어야 합니다.**

### 기존 동작에 미치는 영향

| 기능 | 결과 | 근거 |
|---|---|---|
| 딥링크 `moadongapp://` | 유지 | AppDelegate 위임. 앱이 켜진 상태와 꺼진 상태 모두 시뮬레이터에서 확인 |
| 유니버설 링크 `www.moadong.com` | 유지 (코드 경로 기준) | 같은 위임 경로. 실기기 테스트는 하지 않음 |
| 푸시 탭 → 화면 이동 | 영향 없음 | `UNUserNotificationCenter` 경로라 Scene과 무관 |
| FCM 토큰 등록 | 영향 없음 | 앱 단위 이벤트라 AppDelegate로 계속 들어옴 |
| AppState / 화면 추적 | 영향 없음 | `UIApplication*Notification` 알림 기반이고, Scene 방식에서도 계속 발행됨 |
| AppDelegate 생명주기 콜백 (`applicationDidBecomeActive` 등) | 더 이상 호출 안 됨 | 의존성 전체를 검색했고, 이 콜백을 쓰는 곳은 없음 |

<br />

## 검증

| 항목 | 환경 | 결과 |
|---|---|---|
| Scene 빌드 일반 실행 | iOS 26.2 시뮬레이터, Release | 홈 웹뷰 진입 |
| 앱 실행 중 딥링크 `moadongapp://modal` | 같음 | modal로 이동 |
| 백그라운드 → 복귀 | 같음 | 같은 PID 유지, 화면 유지 |
| 앱이 꺼진 상태에서 딥링크 `moadongapp://modal` | 같음 | modal로 바로 진입 |
| `expo prebuild` 재생성 | 임시 복사본 | SceneDelegate, 매니페스트, pbxproj 항목이 똑같이 생성됨 |
| iOS 27 실행 | iOS 27 베타 실기기, TestFlight 1.7.3 (23) | 홈, 동아리 상세 진입 |
| 1.7.2 실패 재현 | 같은 iOS 27 기기, TestFlight 1.7.2 (22) | 열리지 않음 |

**확인하지 못한 것**
- iOS 27 기기의 크래시 로그에서 `NoSceneLifecycleAdoption`을 직접 보지는 못했습니다. 원인은 외부 사례 2건, 빌드 22의 Xcode 27 기록, 같은 기기에서의 before/after 재현으로 판단했습니다.
- 유니버설 링크와 푸시 탭은 실기기에서 테스트하지 않았습니다.

<br />

## 되돌릴 조건

- Expo SDK가 Scene 생명주기를 기본으로 지원하게 되면, 이 어댑터와 플러그인 코드를 지우고 SDK 기본 구현으로 옮깁니다.
- iPhone Duo처럼 실행 중에 Scene 크기가 바뀌는 기기에서 창이 따라 커지지 않으면, 보류한 대안(`UIWindow(windowScene:)`로 Scene에서 창 생성)으로 전환합니다.

## 남은 일

- [ ] **iPhone Duo 확인:** Xcode 27.1의 iPhone Duo 시뮬레이터에서 접기/펼치기 때 창 크기가 따라가는지 봅니다. Xcode Cloud가 다음 빌드부터 27.1 SDK를 쓸 가능성이 큽니다.
- [ ] `ui/home/components/banner.tsx`가 `Dimensions.get("window")`로 화면 폭을 한 번만 읽습니다. 크기 변화를 따라가도록 바꿉니다(네이티브 폴백 화면이라 우선순위는 낮음).
- [ ] App Store Connect 공지: 2027년 4월부터 iOS 27.1 SDK 이상으로 빌드한 앱은 iPhone Duo 스크린샷이 필수입니다.
- [ ] (선택) `Info.plist`에 `ITSAppUsesNonExemptEncryption = NO`를 넣어, 빌드마다 묻는 Export Compliance 질문을 없앱니다.

## 배운 점

- **빌드 도구가 바뀌면 코드를 안 바꿔도 앱이 깨질 수 있습니다.** Xcode Cloud가 최신 Xcode를 따라가면서 새 SDK 규칙이 조용히 적용됐습니다. 빌드 상세에 찍힌 Xcode 버전이 원인을 확정하는 근거가 됐습니다.
- **빌드 SDK와 기기의 iOS 버전은 다른 축입니다.** 팀원 폰(iOS 26)에서 정상이라는 사실만으로는 문제를 배제할 수 없었습니다.

## 참고

- [iOS 27 UIScene 생명주기 필수화 (티스토리)](https://newland435.tistory.com/139)
- [React Native app crashes on physical iPhone with NoSceneLifecycleAdoption (Stack Overflow)](https://stackoverflow.com/questions/80004869)
- [Prepare - iPhone Duo (Apple Developer)](https://developer.apple.com/iphone-duo/prepare/)
