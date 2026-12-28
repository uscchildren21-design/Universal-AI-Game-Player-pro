name: Build Universal AI Game Player

on:
  workflow_dispatch:
  push:
    paths:
      - 'UniversalAIGamePlayer_v2.zip'

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Extract ZIP
        run: |
          mkdir extracted
          unzip -q UniversalAIGamePlayer_v2.zip -d extracted

      - name: Find Android project
        run: |
          PROJECT_FILE=$(find extracted -name settings.gradle.kts -o -name settings.gradle | head -n 1)
          if [ -z "$PROJECT_FILE" ]; then
            echo "Android Gradle project not found"
            exit 1
          fi
          echo "PROJECT_DIR=$(dirname "$PROJECT_FILE")" >> "$GITHUB_ENV"

      - name: Build and test
        run: |
          gradle -p "$PROJECT_DIR" testDebugUnitTest assembleDebug

      - name: Upload APK
        if: success()
        uses: actions/upload-artifact@v4
        with:
          name: Universal-AI-Game-Player-APK
          path: extracted/**/build/outputs/apk/debug/*.apk
          if-no-files-found: error
