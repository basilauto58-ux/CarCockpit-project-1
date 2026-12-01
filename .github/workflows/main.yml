
name: Build CarCockpit APK

on:
  workflow_dispatch:
  push:
    branches:
      - main

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout project
        uses: actions/checkout@v4

      - name: Setup Java 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Setup Android
        uses: android-actions/setup-android@v3

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Extract Android project
        run: |
          unzip -q "CarCockpit-project-fixed (1).zip" -d proj
          test -f proj/settings.gradle
          test -f proj/app/build.gradle

      - name: Build APK
        run: gradle -p proj assembleDebug --no-daemon

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: CarCockpit-APK
          path: proj/app/build/outputs/apk/debug/app-debug.apk
          if-no-files-found: error
