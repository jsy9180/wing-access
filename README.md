# WING Access

Keyboard and screen-reader control for the Behringer WING family (WING, WING Compact, WING Rack) on **Windows** and **macOS**, developed by **Seongyeol Jang**.

[Download 1.6.0](https://github.com/jsy9180/wing-access/releases/tag/v1.6.0) · [Release notes](docs/RELEASE-NOTES.en.txt) · [Report a problem](https://github.com/jsy9180/wing-access/issues)

## Quick start — Windows

- **Requirements**: Windows 10/11 x64 and .NET Framework 4.8.
- **Install**: Extract `WING-Access-1.6.0-win-x64.zip` into a writable folder and run `bin\WingAccess.exe` (if Windows SmartScreen appears, choose **More info > Run anyway**).
- **Connect or explore**: Connect via **File > Connect to console...**, or explore offline (switch models under **Options > Offline console model**).
- **Update**: Close the app, extract the new ZIP, and copy your `user-data` and `library` folders into the new folder.

## Quick start — macOS

- **Requirements**: macOS 13 (Ventura) or later, Universal binary (Apple Silicon & Intel).
- **Install**: Open `WING-Access-1.6.0-macOS-universal.dmg` (or extract `WING-Access-1.6.0-macOS-universal.zip`) and drag **WING Access.app** into **Applications**.
- **First launch (ad-hoc signed)**: This build is ad-hoc signed rather than Apple-notarized. If macOS Gatekeeper blocks launch, either run `xattr -cr "/Applications/WING Access.app"` in Terminal, or open **System Settings > Privacy & Security** and choose **Open Anyway**.
- **Connect or explore**: Connect via **File > Connect to console...**, or explore offline with VoiceOver and full keyboard navigation.

## Documentation

All features, WING console workflows, setup instructions and keyboard shortcuts are documented in the bilingual User Guide and Shortcut Catalog included in the release packages:

- **Inside the app**: open **Help > User guide** (English or Korean by system language) and press **F1** for active shortcut help.
- **In the Windows package**: open `docs/index.html` in your browser for the 18-chapter User Guide (`docs/guide/en/index.html`, `docs/guide/ko/index.html`) and default Shortcut Catalog (`docs/KEYBOARD-SHORTCUTS.en.html`, `docs/KEYBOARD-SHORTCUTS.ko.html`). The macOS app bundles its macOS-specific User Guide and Shortcut Catalog inside **Help > User guide**.
- **Release notes**: [English](docs/RELEASE-NOTES.en.txt) · [한국어](docs/RELEASE-NOTES.ko.txt)

## Testing status

Tested in live use with NVDA and Sense Reader on a physical **WING Rack** (firmware `3.1.2`). The 1.6.0 Windows and macOS releases passed automated offline, UI/accessibility, and loopback protocol verification; additional live physical-console and VoiceOver/NVDA/Sense Reader reports on full-size WING, WING Compact, and WING Rack are always welcome.

## Terms

Free for individual users. Redistribution is prohibited. See [LICENSE.txt](LICENSE.txt) and [third-party notices](third-party/NOTICE.txt).

---

## 한국어

WING Access는 Behringer WING 제품군(WING, WING Compact, WING Rack)을 키보드와 스크린 리더로 제어하는 **Windows 및 macOS** 프로그램입니다. 개발자는 **Seongyeol Jang**입니다.

[1.6.0 다운로드](https://github.com/jsy9180/wing-access/releases/tag/v1.6.0) · [변경 사항](docs/RELEASE-NOTES.ko.txt) · [문제 제보](https://github.com/jsy9180/wing-access/issues)

### 시작하기 — Windows

- **요구 사양**: Windows 10/11 x64, .NET Framework 4.8
- **실행**: `WING-Access-1.6.0-win-x64.zip` 전체를 쓰기 가능한 폴더에 풀고 `bin\WingAccess.exe`를 실행하십시오(Windows SmartScreen 경고가 표시되면 **추가 정보 > 실행**을 선택하십시오).
- **연결 · 오프라인 연습**: **File > Connect to console...**로 콘솔에 연결하거나 오프라인으로 연습할 수 있습니다(**Options > Offline console model**에서 모델 선택).
- **업데이트**: 앱을 종료한 뒤 새 ZIP을 풀고 기존 `user-data`와 `library` 폴더를 새 폴더로 복사하십시오.

### 시작하기 — macOS

- **요구 사양**: macOS 13(Ventura) 이상, Universal 바이너리(Apple Silicon 및 Intel 지원)
- **설치**: `WING-Access-1.6.0-macOS-universal.dmg`를 열거나 `WING-Access-1.6.0-macOS-universal.zip`을 풀어 **WING Access.app**을 **응용 프로그램(Applications)** 폴더로 옮기십시오.
- **첫 실행(애드혹 서명 안내)**: 현재 macOS 빌드는 Apple 공증 없이 애드혹(ad-hoc) 서명으로 배포됩니다. Gatekeeper 경고가 표시되면 터미널에서 `xattr -cr "/Applications/WING Access.app"`을 실행하거나 **시스템 설정 > 개인정보 보호 및 보안 > 확인 없이 열기**를 선택하십시오.
- **연결 · 오프라인 연습**: **File > Connect to console...**로 연결하거나 VoiceOver와 키보드만으로 오프라인 연습을 시작할 수 있습니다.

### 문서 안내

전체 기능 설명, WING 콘솔 작업 흐름, 설정 방법 및 단축키는 패키지에 포함된 한·영 사용자 가이드와 단축키 카탈로그를 참고하십시오.

- **앱 내부**: **Help > User guide**로 시스템 언어에 맞는 사용자 가이드를 열고, **F1**으로 현재 단축키 목록을 확인합니다.
- **패키지 폴더**: Windows 패키지의 `docs/index.html`을 브라우저에서 열면 18개 장 사용자 가이드(`docs/guide/ko/index.html`, `docs/guide/en/index.html`)와 기본 단축키 카탈로그(`docs/KEYBOARD-SHORTCUTS.ko.html`, `docs/KEYBOARD-SHORTCUTS.en.html`)를 탐색할 수 있습니다. macOS 앱은 macOS 전용 사용자 가이드와 단축키 목록을 **Help > User guide**에 내장하고 있습니다.
- **변경 사항**: [한국어](docs/RELEASE-NOTES.ko.txt) · [English](docs/RELEASE-NOTES.en.txt)

### 검증 현황

NVDA와 센스리더 환경에서 실물 **WING Rack**(펌웨어 `3.1.2`) 라이브 검증을 진행했습니다. 1.6.0 Windows 및 macOS 릴리즈는 자동 오프라인·UI/접근성·루프백 프로토콜 검증을 통과했으며, 풀사이즈 WING·WING Compact·WING Rack 실기기 및 VoiceOver/NVDA/센스리더 실사용 제보를 환영합니다.

### 사용 조건

**개인 사용자 무료 · 재배포 금지**입니다. [LICENSE.txt](LICENSE.txt)와 [제삼자 라이선스 고지](third-party/NOTICE.txt)를 확인하십시오.
