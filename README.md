# VisionFlow Studio 2.9.1

[Windows x64 ZIP 받기](https://github.com/ko9ma7/YoloMacro-Distribution/releases/download/v2.9.1/VisionFlow-Studio-v2.9.1-win-x64.zip) · [SHA-256 파일](https://github.com/ko9ma7/YoloMacro-Distribution/releases/download/v2.9.1/VisionFlow-Studio-v2.9.1-win-x64.zip.sha256) · [사용 설명서](https://github.com/ko9ma7/YoloMacro-Distribution/blob/main/docs/USER_MANUAL_2.9.1.md)

.NET 8 Desktop Runtime x64가 필요합니다. 압축 전체를 새 폴더에 풀고 **VisionFlowStudio.exe**를 실행하세요. 기존 버전과 설정 및 자동 복구 폴더를 분리했습니다. 기존 프로젝트는 이미지 폴더까지 복사한 뒤 관찰 모드로 먼저 확인하세요.

## 달라진 점

- 작은 그림을 찾지 못했을 때 회전 검색에서 반복이 종료되던 문제를 수정했습니다. 일반 비교는 작은 그림에도 동작합니다. 자동 분석은 8×8, 회전·크기 검색은 17×17 이상에서 사용할 수 있습니다.
- 이미지 파일을 계속 열어 두던 문제를 수정했습니다. 기존 파일을 덮어쓸 때 선택한 위치를 유지하고 복구할 초안을 구분합니다.
- 기본 로그와 상태줄에 종료 이유가 표시됩니다. 휠 방향과 칸 수, 동작 반복 횟수, 발견·미발견 분기는 작업을 더블클릭해 설정하세요.

## 확인할 사항

Windows 화면 캡처를 사용하며 DLL 삽입과 외부 메모리 읽기를 지원하지 않습니다. 해당 설정을 사용하는 프로젝트는 이전 버전을 보관하세요. 실사용 환경의 장시간 반복과 다른 창의 포커스 전환은 추가 확인이 필요합니다. 수동 설치용이며 코드 서명과 자동 업데이트는 제공하지 않습니다.

ZIP SHA-256 `50041e8120ed31ed8786345b527aed8cdbb96a67b455762a738fe1895720d94b`

[이전 2.7.1](https://github.com/ko9ma7/YoloMacro-Distribution/releases/tag/v2.7.1) · [YoloMacro 1.4.6](https://github.com/ko9ma7/YoloMacro-Distribution/releases/tag/v1.4.6) · [인증 안내](https://github.com/ko9ma7/YoloMacro-Distribution/blob/main/docs/UNIFIED_WEB_ACTIVATION.md)

[변경 기록](docs/VISIONFLOW_STUDIO_2.9.1.md) · [English](README.en.md)
