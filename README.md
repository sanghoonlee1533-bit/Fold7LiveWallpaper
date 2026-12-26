# 갤럭시 Z 폴드7 — 3-in-1 라이브 배경화면 (Android Studio 프로젝트)

`app/src/main/assets/wallpaper.html`에 완성형 3-in-1 라이브 배경화면 HTML을 내장한 Kotlin `WallpaperService` 프로젝트입니다.

## 주요 구성
- `MainActivity.kt`: 위치 권한 요청(선택) 및 원클릭 `라이브 배경화면 설정하기` 버튼
- `Fold7WallpaperService.kt`: `VirtualDisplay` + `Presentation` 기반 GPU 가속 `WebView` 월페이퍼 엔진
  - `file:///android_asset/wallpaper.html?fs=1&theme=auto` 자동 로드
  - JS/DOM Storage/Geolocation 권한 브리지 지원
  - `onVisibilityChanged` 및 `onDestroy`에서 `window.pauseWallpaper()` / `window.resumeWallpaper()` 호출 및 리소스 정리
- `compileSdk = 35`, `minSdk = 26`, `targetSdk = 35`

## 빌드 및 설치 순서
1. `Fold7LiveWallpaper.zip` 압축 해제
2. Android Studio → **Open** → 압축 해제한 `Fold7LiveWallpaper` 폴더 선택
3. Gradle Sync 완료 대기 (인터넷 연결 필요)
4. 방법 A: 폴드7 개발자 옵션에서 **USB 디버깅** 활성화 후 USB 연결 → 상단 **Run (▶)**
   방법 B: **Build → Build Bundle(s) / APK(s) → Build APK(s)** → 생성된 `app-debug.apk`를 폴드7로 복사해 설치
5. 앱 실행 → (선택) **위치 권한 허용하기** → **라이브 배경화면 설정하기** → 미리보기에서 **배경화면 설정** 선택
