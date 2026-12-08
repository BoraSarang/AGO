# PLAN v1.2 - 미서명 앱 판정·실행 게이트 개선

> **기준**: PLAN v1.0 (`PLAN_v1.0_macos.md`) + v1.1 (`PLAN_v1.1_macos.md`)
> **버전**: v0.4.0 목표
> **작성일**: 2026-12-08
> **작성자**: BoRaSaRang (AI 공동)
> **상태**: 제안. 코드 구현 전. §8의 확정 필요 항목 승인 후 착수.

---

## 0. 첫 산출물 요약

- **변경 1줄**: 미서명·adhoc·개발서명·변조를 하나의 `blocked`로 뭉개지 않고 별도 서명 상태로 판정해, "실행되지 않는 앱"을 실행 가능한 것처럼 보여주지 않는다.
- **영향 1 (참조 지점)**: `AppInspector.parseCodesign`(판정 근거), `GatePipeline` 253~324(phase 전이), `PipelineViewModel.canRun` 37~39(실행 게이트), `VerdictCardView`(카드 문구).
- **영향 2 (정본 위치)**: 정책 정본은 본 문서 §3과 `README.ko.md` 정책 절, 작업 추적은 `docs/TODO.md` M7, UI 문구는 `Resources/*/Localizable.strings` 한/영 parity.
- **영향 3 (예외 조항)**: ad-hoc 서명 금지(PLAN v1.1 §3)는 **유지**한다. 본 계획은 금지를 우회하지 않고, 사용자가 서명을 건너뛴 결과를 정직하게 표시하는 데 한정한다.
- **[NEXT]**: `T-AGO-40` — `parseCodesign`에 `notSigned`/`adHoc` 구분과 단위 테스트 픽스처 추가.

---

## 1. 배경

2026-12-08 Cat Quest III(무서명 arm64 앱) 사례로 0.3.1의 판정 흐름을 재현했다.

재현 결과:

1. 무서명 앱은 `codesign --verify`에서 "code object is not signed at all"로 실패하고, 현재 코드는 이를 `.broken` + note로만 기록한다 (`GatePipeline.swift:253-257`). 전용 상태·카드가 없다.
2. 서명 확인 다이얼로그는 뜨지만 `skipSigning` 기본값이 `true`라 그대로 건너뛰기 쉽다 (`PipelineViewModel.swift:21`). 건너뛴 앱은 무서명 상태로 남고, arm64 macOS 커널 코드서명 검사에서 즉시 종료된다. AGO는 이 사실을 사전에 알리지 않는다.
3. 사용자가 서명을 진행해도 Apple Development 신원은 `spctl`에서 거부된다. 현재 코드는 이를 `.blocked`로 만들고 카드 제목을 **"변조 의심"** 으로 표시한다 (`VerdictCardView.warningTitle`). 서명만 한 앱이 변조 앱처럼 보인다.
4. `spctlAllowGate`는 로그 문구만 바꾸고 phase는 바꾸지 않는다. 결과적으로 초록 `ready`는 공증된 Developer ID 앱에만 열리고, AGO가 실제로 돕는 대상(무서명·개발서명)은 전부 `blocked`로 끝난다.
5. 실행은 Terminal AppleScript 위임을 먼저 시도한다. 자동화 권한이 거부되면 실행 자체가 실패할 수 있으나, 사용자에게 원인과 대안을 안내하지 않는다.

즉, 문제는 "서명을 대신 해주지 않는다"가 아니라 **"서명이 없으면 실행되지 않는다"는 사실을 숨긴 채 실행 버튼을 활성화한다**는 점이다.

## 2. 목표 / 비목표

### 목표
- 서명 상태를 `notSigned` / `adHoc` / `developerSigned` / `notarized` / `invalid`로 구분한다.
- 실행 불가 상태(무서명 arm64)를 명시적 phase·카드·비활성 실행 버튼으로 표현한다.
- 개발서명 + Gatekeeper 거부를 변조 의심과 분리해 안내한다.
- 서명을 건너뛸 때의 결과(실행 불가)를 다이얼로그와 카드에 명시한다.
- 실행 경로 실패(자동화 권한 거부 등) 시 로그와 안내 문구를 남긴다.

### 비목표
- ad-hoc 서명 자동 수행 (정책상 금지 유지).
- Gatekeeper·공증 우회, `xattr` 외 추가 차단 해제.
- 실행 후 프로세스 생존 감시로 SIGKILL을 역추적하는 기능 (1차 범위 제외).
- Developer ID 서명 자동화.

## 3. 정책 (v1.1 §3 유지)

| 항목 | v1.1 | v1.2 |
|---|---|---|
| `codesign --force --sign -` (adhoc) | 금지 | **금지 유지** |
| 실명 개발자 신원 서명 (확인 후) | 허용 | 허용 (유지) |
| 사용자 확인 없는 자동 실행 | 금지 | 금지 (유지) |
| 무서명 앱 실행 버튼 | 활성(실행 실패) | **비활성 + 서명 유도** |
| ad-hoc 앱 실행 | 체크박스 후 허용 | 체크박스 후 허용 (이미 서명된 상태는 존중) |

- AGO는 ad-hoc 서명을 **만들지 않는다**. 이미 ad-hoc으로 서명된 앱은 사용자가 만든 상태이므로 실행 게이트만 적용한다.
- 정책상 막다른 길을 없애기 위해, 무서명 앱에는 "본인 Apple Development 신원으로 서명" 경로를 1차 CTA로 제시한다. 신원이 없으면 기존 미등록 안내 시트(Xcode 로그인)로 연결한다.

## 4. 동작 명세

### 4.1 서명 상태 모델

`AppInspector.parseCodesign` 결과에 다음 필드를 추가한다.

```swift
enum SignatureState: String {
    case notSigned      // code object is not signed at all
    case adHoc          // Signature=adhoc, flags=0x2(adhoc)
    case developerSigned // Authority=Apple Development / Apple Distribution, verify 통과
    case notarized      // Developer ID + spctl accepted
    case invalid        // verify 실패(변조·손상)
    case unknown
}
```

파싱 근거:
- `codesign --verify --deep --strict` stderr: `code object is not signed at all` → `notSigned`.
- `codesign -dv --verbose=4`: `Signature=adhoc` 또는 `flags=0x2(adhoc)` → `adHoc`.
- `Authority=Developer ID Application` + `spctl` accepted → `notarized`.
- `Authority=Apple Development`/`Apple Distribution` + verify 통과 → `developerSigned`.
- verify 실패 + 변조 파일 목록 존재 → `invalid` (기존 `modifiedFiles` 증거 유지).

`PipelineVerdict`에 `signatureState`, `gatekeeperAccepted: Bool`을 추가한다. 기존 `codesignValid`·`signed`는 호환용으로 유지하되 판정의 정본은 `signatureState`로 둔다.

### 4.2 판정 매트릭스

| 서명 상태 | 변조 증거 | spctl | phase | 카드 | 실행 버튼 |
|---|---|---|---|---|---|
| notSigned | 없음 | rejected | **`.needsSignature`** (신규) | "서명 없음 — 이 Mac에서는 실행되지 않습니다" + `서명하기` CTA | 비활성 |
| notSigned | 있음 | rejected | `.needsSignature` | 변조 경고(우선) + 서명 CTA (증거 고정) | 비활성 |
| adHoc | 없음 | rejected | `.blocked` | "임시 서명(adhoc) — 실행은 가능, Gatekeeper 미승인" | 체크박스 후 활성 |
| developerSigned | 없음 | rejected | `.blocked` | "개발용 서명 — 변조 아님, Gatekeeper 미승인" | 체크박스 후 활성 |
| notarized | 없음 | accepted | `.ready` | 기존 통과 카드 | 활성 |
| invalid | 있음 | any | `.blocked` | 변조 의심(기존 빨간 카드) | 체크박스 후 활성 |
| invalid | 없음 | any | `.blocked` | "서명 검증 실패" (기존 broken 문구) | 체크박스 후 활성 |
| any | — | — | `.verifying` 실패 | `.broken` | 기존 실패 카드 | 비활성 |

- `.needsSignature`는 `.blocked`와 구분되는 안정 상태다. 타임라인에서는 서명 단계 미완료로 표시하고, 실행 단계에 `lock` 아이콘을 쓴다.
- `canRun`은 `phase == .ready || (phase == .blocked && acknowledged)`로 명시한다. `.needsSignature`는 어떤 경우에도 `false`.

### 4.3 카드 문구 (한/영 parity)

| 키 | ko | en |
|---|---|---|
| `verdict.unsignedTitle` | 서명 없음 — 이 Mac에서는 실행되지 않습니다 | Not signed — macOS will not run this app |
| `verdict.unsignedBody` | arm64 macOS는 서명 없는 앱을 즉시 종료합니다. 본인 개발자 신원으로 서명하면 실행할 수 있습니다. | On arm64 macOS an unsigned app is terminated at launch. Sign it with your own developer identity to run it. |
| `verdict.unsignedCTA` | 개발자 신원으로 서명하기 | Sign with my developer identity |
| `verdict.unsignedSkip` | 서명 없이 두기 (실행 불가) | Leave unsigned (cannot run) |
| `verdict.adHocTitle` | 임시 서명(adhoc) — Gatekeeper 미승인 | Ad-hoc signed — not approved by Gatekeeper |
| `verdict.adHocBody` | 실행은 가능하지만 배포용 서명이 아닙니다. 출처를 확인한 뒤 실행하세요. | It can run locally, but this is not a distribution signature. Verify the source before running. |
| `verdict.devSignedTitle` | 개발용 서명 — 변조 아님, Gatekeeper 미승인 | Development signature — not tampered, not Gatekeeper-approved |
| `verdict.devSignedBody` | 파일 변조 증거는 없습니다. 본인 서명이므로 신뢰할 수 있으면 실행하세요. | No tampering evidence. Since you signed it yourself, run it if you trust it. |
| `pipe.needsSignature` | 서명이 없어 실행할 수 없습니다 — 서명 단계로 돌아갑니다 | Cannot run without a signature — returning to the signing step |

- 기존 `verdict.devTitle`은 `developerSigned`에 재사용하되, 제목만으로 변조와 구분되도록 본문을 분리한다.
- 변조 카드(`modifiedFiles` 비어 있지 않음)는 서명 상태와 무관하게 최우선으로 표시한다.

### 4.4 서명 확인 다이얼로그

- `signatureState == .notSigned`이면 `skipSigning` 전역 설정과 무관하게 **항상 다이얼로그를 띄운다** (자동 스킵 무시). 건너뛰기는 "실행 불가"를 명시한 보조 버튼으로만 제공한다.
- 다이얼로그 본문에 결과를 1줄 추가: "건너뛰면 이 앱은 실행되지 않습니다." / "If you skip, this app will not run."
- `adHoc`·`developerSigned`는 기존 자동 스킵 동작을 유지한다(이미 실행 가능한 서명이 있으므로).
- 신원이 없으면 기존 `SignIdentitySheet`(Xcode 로그인 안내)로 연결하고, 카드의 CTA도 같은 시트를 연다.

### 4.5 실행 경로 안내

- `launch()`는 Terminal AppleScript → `open` → `launchctl asuser` 순서를 유지하되, 각 시도 결과를 로그에 남긴다.
- AppleScript 오류 `-1743`(자동화 권한 거부) 감지 시: Terminal 위임을 건너뛰고 `open`으로 폴백하며, 로그에 "시스템 설정 > 개인정보 보호 및 보안 > 자동화에서 AGO 허용" 안내를 1줄 남긴다.
- 실행 버튼 비활성 상태에서 왜 눌리지 않는지 툴팁: "서명이 없어 실행할 수 없습니다".

### 4.6 서명 후 재평가

- 서명 성공 후 `codesign --verify` + `spctl`을 다시 수행해 `signatureState`를 `developerSigned`로 갱신한다.
- 변조 증거(`modifiedFiles`)는 서명 후에도 유지한다(PLAN v1.1 §2.1).
- 개발서명은 `spctl` 거부가 정상이므로, 재평가 결과가 rejected여도 카드는 "개발용 서명 — 변조 아님"으로 표시한다.

## 5. 파일 변경 목록

| 파일 | 변경 |
|---|---|
| `Sources/AGO/Core/AppInspector.swift` | `SignatureState` 파싱(`parseCodesign`), `spctl` 결과를 verdict에 전달, 픽스처 대응 |
| `Sources/AGO/Core/GatePipeline.swift` | `.needsSignature` phase, 무서명 시 서명 다이얼로그 강제, 판정 매트릭스 적용, 실행 경로 로그 |
| `Sources/AGO/Core/PipelineViewModel.swift` | `canRun` 명시, `signatureState` 노출, 카드 CTA → 서명 시트 연결 |
| `Sources/AGO/Views/VerdictCardView.swift` | 무서명·adhoc·개발서명 카드 분기, CTA 버튼 |
| `Sources/AGO/Views/PipelineTimelineView.swift` | `.needsSignature` 매핑(서명 미완료·실행 잠금) |
| `Sources/AGO/App/AGOApp.swift` | 다이얼로그 문구(건너뛰기 결과), 툴팁 |
| `Sources/AGO/Resources/{ko,en}.lproj/Localizable.strings` | §4.3 키 추가, 기존 `devTitle` 정리 |
| `Tests/AGOTests/PipelineTests.swift` | 상태 파싱 6종, 판정 매트릭스, `canRun` 게이트, 다이얼로그 강제 조건 |
| `docs/TODO.md` | M7(v0.4.0) T-AGO-40~45 등록 |
| `docs/DESIGN.md` | 판정 카드 변형·문구 매트릭스 |
| `README.ko.md` / `README.md` | "알려진 한계" — 무서명 앱은 자동 해결하지 않음, 서명 필요 |
| `docs/CHANGELOG.md` | v0.4.0 항목 (구현·검증 후) |

## 6. 테스트 계획

단위 테스트(픽스처 기반, 실제 앱 불필요):
1. `parseCodesign`: 무서명 / adhoc / Apple Development / Developer ID+accepted / verify 실패+변조 / 알 수 없음.
2. 판정 매트릭스 7행: phase·카드 종류·`canRun`.
3. 무서명 + `skipSigning = true` → 다이얼로그 강제.
4. 개발서명 + spctl rejected → 변조 카드가 아닌 개발서명 카드.
5. `.needsSignature`에서 `run()` 무시.

수동 검증:
- Cat Quest III 사본: 무서명 → 카드·비활성 확인 → 개발서명 → "개발용 서명" 카드 → 체크박스 → 실행.
- 자동화 권한 거부 상태에서 실행 → 폴백 로그·안내 확인.
- 공증 앱 1종 → 기존 `ready` 유지 확인.

## 7. 완료 정의 (DoD)

- 단위 테스트 전 통과 + `./build_and_run.sh build macos` 성공.
- 무서명 앱에서 실행 버튼이 활성화되지 않고, 카드 CTA로 서명 흐름에 진입한다.
- 개발서명 앱 카드에 "변조" 문구가 나오지 않는다.
- 한/영 문자열 키 parity, `docs/CHANGELOG.md` v0.4.0 기록.
- 실기 판정(서명·실행·자동화 권한)은 사용자 확인 절차 1줄로 남긴다.

## 8. 확정 필요 (사용자)

1. **`.needsSignature` phase 추가** vs `.blocked` 재사용 — 제안: 신규 phase. 타임라인·테스트 변경이 늘지만 "실행 불가"가 안정 상태로 남는다.
2. **무서명 앱에서 자동 스킵 무시** — 제안: 무조건 다이얼로그. 전역 `skipSigning` 설정은 유효 서명이 있는 앱에만 적용.
3. **ad-hoc 수동 명령 안내** — 제안: 넣지 않음. 정책(§3)과 충돌 소지가 있고, Apple Development 신원 경로로 충분하다.
4. **버전·마일스톤** — v0.4.0 / M7로 등록.

## 9. 작업 분해 (T-AGO-40~45)

| ID | 작업 | 의존 |
|---|---|---|
| T-AGO-40 | `SignatureState` 파싱 + 단위 테스트 픽스처 | — |
| T-AGO-41 | 판정 매트릭스·`canRun` 게이트·`.needsSignature` phase | 40 |
| T-AGO-42 | 카드 분기·CTA·다이얼로그 문구(한/영) | 41 |
| T-AGO-43 | 실행 경로 폴백 로그·자동화 권한 안내 | 41 |
| T-AGO-44 | README 한계·DESIGN 카드 명세·도움말 반영 | 42 |
| T-AGO-45 | Cat Quest III 실기 검증 + CHANGELOG v0.4.0 | 42, 43 |
