name: Build Android AAB

on:
  workflow_dispatch:
  push:
    branches: [ main ]

jobs:
  build-aab:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js 22
        uses: actions/setup-node@v4
        with:
          node-version: '22'

      - name: Setup Java 21
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '21'

      - name: Setup Android SDK (API 36)
        uses: android-actions/setup-android@v3

      - name: Install Capacitor & build Android project
        run: |
          mkdir -p www
          cp index.html www/index.html
          npm init -y
          npm install @capacitor/core @capacitor/cli @capacitor/android \
            @capacitor/app @capacitor/haptics @capacitor/preferences \
            @capacitor/filesystem @capacitor/share @capacitor/status-bar \
            @capacitor-community/keep-awake @capacitor-community/text-to-speech
          npx cap add android
          # Force landscape & vibrate permission
          sed -i 's/android:exported="true"/android:exported="true" android:screenOrientation="sensorLandscape"/g' android/app/src/main/AndroidManifest.xml
          sed -i 's/<application/<uses-permission android:name="android.permission.VIBRATE" \/>\n    <application/g' android/app/src/main/AndroidManifest.xml
          # Set versionCode & versionName
          sed -i 's/versionCode 1/versionCode 106/g' android/app/build.gradle
          sed -i 's/versionName "1.0"/versionName "1.0.6"/g' android/app/build.gradle
          npx cap sync android

      - name: Build Android App Bundle (.aab)
        working-directory: android
        run: |
          chmod +x gradlew
          ./gradlew bundleRelease

      - name: Upload AAB Artifact
        uses: actions/upload-artifact@v4
        with:
          name: apex-swell-aab
          path: android/app/build/outputs/bundle/release/*.aab