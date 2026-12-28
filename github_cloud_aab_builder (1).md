name: Build Android AAB
on:
  workflow_dispatch:
  push:
    branches:
      - main

jobs:
  build-aab:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js 22
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Setup Java 21
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 21

      - name: Accept Android SDK Licenses
        run: yes | $ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager --licenses || true

      - name: Install Capacitor & build Android project
        run: mkdir -p www && cp index.html www/index.html && npm init -y && npm install --legacy-peer-deps @capacitor/core@6 @capacitor/cli@6 @capacitor/android@6 @capacitor/app@6 @capacitor/haptics@6 @capacitor/preferences@6 @capacitor/filesystem@6 @capacitor/share@6 @capacitor/status-bar@6 @capacitor-community/keep-awake@5 @capacitor-community/text-to-speech@5 && npx cap add android && sed -i 's/versionCode 1/versionCode 106/g' android/app/build.gradle && npx cap sync android

      - name: Build Android App Bundle
        working-directory: android
        run: chmod +x gradlew && ./gradlew bundleRelease

      - name: Sign Android App Bundle
        env:
          KS_PASS: ${{ secrets.KEYSTORE_PASSWORD }}
        run: |
          keytool -genkeypair -v \
            -keystore android/upload-key.jks \
            -alias apexswell \
            -keyalg RSA -keysize 2048 -validity 10000 \
            -storepass "$KS_PASS" -keypass "$KS_PASS" \
            -dname "CN=Apex Swell, OU=Games, O=Apex Swell, L=Dewas, ST=MP, C=IN"
          cp android/app/build/outputs/bundle/release/app-release.aab android/app/build/outputs/bundle/release/app-release-signed.aab
          jarsigner -verbose \
            -sigalg SHA256withRSA -digestalg SHA-256 \
            -keystore android/upload-key.jks \
            -storepass "$KS_PASS" -keypass "$KS_PASS" \
            android/app/build/outputs/bundle/release/app-release-signed.aab apexswell

      - name: Upload Signed AAB Artifact
        uses: actions/upload-artifact@v4
        with:
          name: apex-swell-signed-aab
          path: android/app/build/outputs/bundle/release/app-release-signed.aab