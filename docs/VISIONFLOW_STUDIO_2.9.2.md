# VisionFlow Studio 2.9.2

[이미지·키 순서 기획과 예시](https://github.com/ko9ma7/YoloMacro-Distribution/blob/main/docs/IMAGE_INPUT_DESIGN_2.9.2.md) · 이미지 단계에서 **키 누르기 → W S D A → 키별로 나누기**를 선택하세요. 각 키의 대기는 따로 수정할 수 있습니다. 조합키는 **키 지정**으로 입력하세요.

[Windows x64 ZIP 받기](https://github.com/ko9ma7/YoloMacro-Distribution/releases/download/v2.9.2/VisionFlow-Studio-v2.9.2-win-x64.zip) · [SHA-256 파일](https://github.com/ko9ma7/YoloMacro-Distribution/releases/download/v2.9.2/VisionFlow-Studio-v2.9.2-win-x64.zip.sha256) · [사용 설명서](https://github.com/ko9ma7/YoloMacro-Distribution/blob/main/docs/USER_MANUAL_2.9.2.md)

.NET 8 Desktop Runtime x64가 필요합니다. 압축 전체를 새 폴더에 풀고 **VisionFlowStudio.exe**를 실행하세요. 기존 버전과 설정 및 자동 복구 폴더를 분리했습니다. 기존 프로젝트는 이미지 폴더까지 복사한 뒤 관찰 모드로 먼저 확인하세요.

## 아래로 여러 번 스크롤하기

**액션 → 스크롤 동작 추가…** 또는 **액션 → 새 작업 만들기… → 스크롤**을 선택하세요. 기존 스크롤 작업은 더블클릭해서 수정합니다. 이미지를 등록할 필요가 없습니다.

| 원하는 동작 | 방향 | 한 번에 이동할 칸 수 | 반복 횟수 | 반복 간격 |
|---|---|---:|---:|---:|
| 한 번에 3칸 내리기 (기본) | 아래로 | 3 | 1 | 사용 안 함 |
| 천천히 한 칸씩 다섯 번 내리기 | 아래로 | 1 | 5 | 0.5초 |
| 두 칸씩 세 번 올리기 | 위로 | 2 | 3 | 0.3초 |

- **반복 횟수**에 2 이상을 입력하면 **반복 간격**이 활성화됩니다. 한 번에 1~100칸, 1~100회, 간격은 0~60초까지 입력할 수 있습니다. 마지막 입력 뒤에는 반복 간격만큼 기다리지 않습니다.
- 파란 요약에서 총 칸 수를 확인하세요. 한 칸은 마우스 휠 한 눈금입니다. 실제 이동하는 줄 수는 대상 앱에 따라 다릅니다. 스크롤할 영역이 창 가운데가 아니라면 위치를 바꾸세요.
- **이미지를 찾았을 때만** 스크롤하려면 이미지 단계 → 마우스 동작 → 휠 스크롤을 선택하세요. 여기서 동작 반복은 추가 키 입력까지 함께 반복합니다. **목록 반복**은 프로젝트 전체를 다시 실행합니다.
- **시간 제한**은 반복 대기도 포함합니다. 예를 들어 1초 간격 15회는 대기만 14초이므로 상세 설정에서 기본 10초보다 긴 시간을 지정하세요. 중지를 누르면 남은 반복을 취소합니다.
- 이전 프로젝트의 단독 스크롤은 기본 1회로 열립니다. 새 반복 설정을 보존하려면 2.9.2에서 저장하고 실행하세요. 2.9.1용 원본을 따로 보관하세요.

## 이전 버전에서 이어진 개선

- 작은 그림을 찾지 못했을 때 회전 검색에서 반복이 종료되던 문제를 수정했습니다. 일반 비교는 작은 그림에도 동작합니다. 자동 분석은 8×8, 회전·크기 검색은 17×17 이상에서 사용할 수 있습니다.
- 이미지 파일을 계속 열어 두던 문제를 수정했습니다. 기존 파일을 덮어쓸 때 선택한 위치를 유지하고 복구할 초안을 구분합니다.
- 기본 로그와 상태줄에 종료 이유가 표시됩니다. 휠 방향과 칸 수, 동작 반복 횟수, 발견·미발견 분기는 작업을 더블클릭해 설정하세요.

## 확인할 사항

Windows 화면 캡처를 사용하며 DLL 삽입과 외부 메모리 읽기를 지원하지 않습니다. 해당 설정을 사용하는 프로젝트는 이전 버전을 보관하세요. 실사용 환경의 장시간 반복과 다른 창의 포커스 전환은 추가 확인이 필요합니다. 수동 설치용이며 코드 서명과 자동 업데이트는 제공하지 않습니다.

ZIP SHA-256 `371300044b5fcdae921e1e4cb2ed2512a8e37cf874fc393d177b016b720d130e`

[이전 2.9.2](https://github.com/ko9ma7/YoloMacro-Distribution/releases/tag/v2.9.2) · [2.9.1](https://github.com/ko9ma7/YoloMacro-Distribution/releases/tag/v2.9.1) · [2.7.1](https://github.com/ko9ma7/YoloMacro-Distribution/releases/tag/v2.7.1) · [YoloMacro 1.4.6](https://github.com/ko9ma7/YoloMacro-Distribution/releases/tag/v1.4.6) · [인증 안내](https://github.com/ko9ma7/YoloMacro-Distribution/blob/main/docs/UNIFIED_WEB_ACTIVATION.md)
