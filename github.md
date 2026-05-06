# Global Habit 자동 앱 빌드 스크립트 (GitHub Actions)

이 코드는 GitHub의 서버를 빌려 Android Studio 없이도 `.aab` 파일을 만들어주는 마법 같은 스크립트입니다.

## 📋 사용 방법
1. GitHub 저장소(Repository) 상단 메뉴에서 **[Actions]** 탭을 클릭합니다.
2. **'set up a workflow yourself'**를 클릭합니다.
3. 파일 이름을 `android-build.yml`로 바꾸고, 아래 코드를 전체 복사해서 붙여넣으세요.
4. 오른쪽 상단의 **[Commit changes...]** 버튼을 누르면 빌드가 시작됩니다.

---

```yaml
name: Build Android App Bundle

on:
  push:
    branches: [ main ]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v3

      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 18

      - name: Install Dependencies
        run: |
          npm install
          npm install @capacitor/core @capacitor/cli @capacitor/android

      - name: Initialize Capacitor
        run: |
          npx cap init "Global Habit" "app.globalhabit.stitch" --web-dir .
          npx cap add android

      - name: Set up JDK 17
        uses: actions/setup-java@v3
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: Build Android App Bundle (.aab)
        run: |
          cd android
          ./gradlew bundleRelease

      - name: Upload .aab Artifact
        uses: actions/upload-artifact@v3
        with:
          name: app-release-bundle
          path: android/app/build/outputs/bundle/release/app-release.aab
```

---

## 💡 빌드가 끝나면?
- 약 5~10분 후 **Actions** 탭에서 완료된 작업(초록색 체크표시)을 클릭하세요.
- 하단 **Artifacts** 섹션에 생성된 `app-release-bundle`을 다운로드하면 됩니다!
