# Be ODYSSEUS

**AR 양궁 게임과 실시간 자세 분석을 결합한 2026 공학제 프로젝트입니다.**

스마트폰을 활에 장착해 AR 공간의 몬스터를 조준하고, 가속도 센서로 발사를 감지합니다. 태블릿은 카메라로 사용자의 자세를 추정하고, 게임 기록과 함께 자세 피드백 및 결과를 제공합니다. 두 기기는 같은 Wi-Fi에서 UDP로 직접 통신합니다.

## 주요 기능

| 스마트폰 · Unity | 태블릿 · Android |
| --- | --- |
| ARCore 기반 공간 조준 및 정면 캘리브레이션 | CameraX 카메라 입력 및 LiteRT 자세 추론 |
| 가속도 센서 기반 발사 감지와 반동 보정 | YOLO 포즈 모델 기반 관절 추적 및 자세 지표 계산 |
| 튜토리얼과 3개 몬스터 스테이지 | 자세 경고 및 TTS 음성 피드백 |
| 명중률·정확도·조준 안정도 측정 | 스테이지별 자세 데이터 수집과 최종 결과 계산 |
| 4자리 코드 페어링과 게임 이벤트 전송 | 스마트폰 연결 및 게임 이벤트 수신 |

## 프로젝트 구성

```text
.
├── BeODYSSEUS_SmartPhone/
│   └── Be-ODYSSEUS-main/          # Unity 프로젝트 루트
│       ├── Assets/               # 스크립트, 씬, 아트, 설정
│       ├── Packages/
│       ├── ProjectSettings/
│       └── docs/                 # 설계 및 통신 규격
├── BeODYSSEUS_Tablet/
│   └── BeOdysseus-Tablet-main/    # Android Studio 프로젝트 루트
│       ├── app/src/main/         # Kotlin 코드, 리소스, 포즈 모델
│       ├── app/src/test/         # 자세 평가·결과·통신 단위 테스트
│       └── gradle/               # Wrapper 및 버전 카탈로그
├── .gitattributes
├── .gitignore
└── LICENSE
```

## 개발 환경

| 항목 | 프로젝트 설정 |
| --- | --- |
| Unity Editor | **6000.6.3f1** |
| 스마트폰 플랫폼 | Android, AR Foundation / ARCore, Input System |
| 태블릿 언어 | Kotlin 2.0.21 |
| Android Gradle Plugin / Gradle | 8.9.1 / 8.11.1 |
| 태블릿 SDK | compileSdk 36 / targetSdk 35 / minSdk 26 (Android 8.0) |
| 태블릿 Gradle 실행 JDK | 17 (소스 및 JVM 타깃 11) |
| 태블릿 추론 모델 | `app/src/main/assets/yolo26n-pose_w8a32.tflite` |

## 시작하기

### 저장소 복제

Unity 이미지·폰트 등은 Git LFS로 관리합니다. Git LFS를 설치한 환경에서 복제하세요.

```bash
git lfs install
git clone https://github.com/east-ant/Be_ODYSSEUS.git
cd Be_ODYSSEUS
git lfs pull
```

### 스마트폰 앱

1. Unity Hub에 **6000.6.3f1**과 Android Build Support, SDK/NDK 및 OpenJDK 모듈을 설치합니다.
2. `BeODYSSEUS_SmartPhone/Be-ODYSSEUS-main`을 프로젝트로 엽니다.
3. 패키지 복원과 에셋 임포트가 끝나면 `Assets/Scenes/Game.unity`를 엽니다.
4. Android 빌드 대상으로 전환하고 ARCore 지원 스마트폰을 연결합니다.
5. **Build And Run**으로 실행한 뒤 카메라 권한을 허용합니다.

AR 추적과 센서 발사 감지는 Android 실기기에서 확인해야 합니다. 기존 기술 문서의 시험 기기는 Galaxy S23 Ultra입니다.

### 태블릿 앱

1. Android Studio에서 `BeODYSSEUS_Tablet/BeOdysseus-Tablet-main`을 엽니다.
2. Gradle JDK 17 및 Android SDK Platform 36을 설정하고 Gradle Sync를 수행합니다.
3. Android 8.0 이상 태블릿에 `app`을 실행하고 카메라 권한을 허용합니다.
4. 카메라에 사용자의 상체와 팔이 들어오도록 배치합니다.

Windows PowerShell에서 디버그 APK 빌드와 단위 테스트를 실행할 수 있습니다.

```powershell
cd BeODYSSEUS_Tablet/BeOdysseus-Tablet-main
.\gradlew.bat assembleDebug
.\gradlew.bat testDebugUnitTest
```

SDK 경로는 Android Studio가 생성하는 `local.properties`에 설정하며 Git에서 제외합니다. APK는 `app/build/outputs/apk/debug/`에 생성됩니다.

### 두 기기 연결 및 플레이

1. 스마트폰과 태블릿을 같은 Wi-Fi에 연결합니다.
2. 스마트폰의 **태블릿 연결** 화면에서 4자리 코드를 확인합니다.
3. 태블릿에 코드를 입력해 페어링합니다.
4. 스마트폰에서 정면 기준을 설정하고 튜토리얼 및 스테이지를 진행합니다.
5. 태블릿에서 자세 피드백과 결과를 확인합니다.

UDP 수신 포트는 **스마트폰 47800**, **태블릿 47801**입니다. 연결이 되지 않으면 같은 네트워크인지, 공유기의 기기 간 통신 차단(AP isolation) 및 브로드캐스트 제한이 있는지 확인하세요.

## 설계 문서

- [핵심 기술](BeODYSSEUS_SmartPhone/Be-ODYSSEUS-main/docs/CORE_TECHNOLOGIES.md): AR 조준, 센서 처리, 명중 판정 및 기록 전송
- [게임 시스템 구조](BeODYSSEUS_SmartPhone/Be-ODYSSEUS-main/docs/GAME_SYSTEM_STRUCTURE.md): 게임 흐름과 구현 구조
- [스마트폰–태블릿 통신 규격](BeODYSSEUS_SmartPhone/Be-ODYSSEUS-main/docs/TABLET_LINK_PROTOCOL.md): UDP JSON 메시지와 페어링 절차

## 저장소 관리

Unity의 `Assets`와 `.meta`, `Packages`, `ProjectSettings`, Android 소스·리소스·모델 및 Gradle Wrapper를 포함합니다. 빌드 산출물, 캐시, 개인 IDE 설정, SDK 로컬 경로, 환경 변수 파일과 서명 키는 `.gitignore`로 제외합니다.

## 라이선스

기존 [MIT License](LICENSE)를 유지합니다. 외부 패키지·모델·폰트 등은 각 배포처의 라이선스를 따릅니다.
