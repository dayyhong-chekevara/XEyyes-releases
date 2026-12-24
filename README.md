# XEyes

마우스를 따라다니는 눈입니다. 옛 유닉스 화면에 있던 `xeyes`를 Mac과 Windows용으로 새로 만들었습니다.

![XEyes: 마우스를 보는 눈, 휠을 돌리면 내려오는 눈꺼풀, 오래 쉬면 생기는 핏줄](preview.png)

## 내려받기

| 내 컴퓨터 | 파일 |
|---|---|
| **Mac** (인텔·애플 실리콘 공용, macOS 11 이상) | [**XEyes.dmg**](https://github.com/dayyhong-chekevara/xeyes-releases/releases/latest/download/XEyes.dmg) |
| **Windows** 10/11 (64비트) | [**XEyes.exe**](https://github.com/dayyhong-chekevara/xeyes-releases/releases/latest/download/XEyes.exe) |

Mac에서 설치 마법사가 편하면 [XEyes.pkg](https://github.com/dayyhong-chekevara/xeyes-releases/releases/latest/download/XEyes.pkg)를 받으세요. 이전 버전은 [Releases](https://github.com/dayyhong-chekevara/xeyes-releases/releases)에 있습니다.

## 설치

- **Mac:** `XEyes.dmg`를 열고 XEyes를 **Applications** 폴더로 끌어다 놓은 뒤 실행합니다.
- **Windows:** 설치 과정이 없습니다. `XEyes.exe`를 원하는 폴더에 두고 실행합니다.

### 처음 실행할 때

유료 인증서로 서명하지 않은 앱이라 처음 한 번 경고가 나옵니다.

- **Mac:** 경고 창을 닫고 **시스템 설정 → 개인정보 보호 및 보안**을 연 다음, 아래쪽의 XEyes 항목에서 **그래도 열기**(Open Anyway)를 누릅니다.
- **Windows:** "Windows의 PC 보호" 창에서 **추가 정보 → 실행**을 누릅니다.

받은 파일이 원본인지 확인하려면 각 버전에 함께 올라가는 `SHA256SUMS.txt`와 비교하세요.

## 할 수 있는 일

- **눈:** 끌어서 옮기고, 가장자리를 끌어 크기를 바꿉니다. 눈동자 위에서 휠을 돌리면 투명도가 바뀝니다.
- **눈꺼풀:** 마우스 휠을 돌리면 눈꺼풀이 내려왔다 올라갑니다.
- **핏줄:** 마우스를 오래 쉬면 눈이 충혈됩니다. (기본 3분)
- **마우스 좌표:** 눈 아래에 현재 좌표가, 드래그할 때는 가로 × 세로 크기가 나옵니다.
- **픽셀정보 (W × H):** **Shift**를 누른 채 드래그하면 화면이 멈추고 사각형과 가로 × 세로 픽셀 크기가 보입니다. 버튼을 놓으면 원래 화면으로 돌아오고, 저장은 하지 않습니다. 웹페이지나 문서 위에서도 글자가 선택되지 않습니다. (1.0.3부터)
- **화면 캡처:** **Ctrl + Shift**를 누른 채 드래그하면 화면이 멈추고, 고른 부분이 바탕화면에 `날짜_시간.png`로 바로 저장됩니다. Mac에서는 Control(⌃) + Shift입니다.
- **설정:** 눈을 오른쪽 클릭하면 크기, 색, 자동 시작 등을 바꿀 수 있습니다.

픽셀정보와 캡처는 도중에 오른쪽 클릭하면 취소됩니다. 다른 프로그램에서 Shift + 드래그를 써야 할 때는 눈을 오른쪽 클릭해 **드래그 픽셀정보**(1.0.3에서는 "드래그 크기 재기")를 잠시 끄세요.

### 필요한 권한 (Mac)

- **화면 기록:** 화면 캡처를 처음 쓸 때 묻습니다. 허용한 뒤 XEyes를 다시 실행하세요. 허용하지 않으면 캡처는 되지 않고, 픽셀정보는 화면을 멈추지 않은 채 사각형만 보여 줍니다.
- **손쉬운 사용:** 드래그 픽셀정보가 켜져 있을 때 Shift + 클릭을 처음 하면 묻습니다. 허용하지 않으면 Shift + 클릭을 한 번 더 눌러야 합니다.

## 업데이트와 삭제

- **업데이트:** XEyes를 종료하고 새 파일로 바꾸면 됩니다. 설정은 그대로 유지됩니다. Mac은 위의 권한을 다시 허용해야 할 수 있습니다.
- **삭제:** 설정에서 자동 시작을 끄고, 앱을 종료한 뒤 지웁니다. 설정 파일까지 지우려면 아래 위치를 지우세요.
  - Mac: `~/Library/Application Support/XEyes`, `~/Library/Preferences/local.xeyes.plist`
  - Windows: `%APPDATA%\XEyes`

## 저작권

© 2026 책에바라 출판사. All rights reserved.

셔터음: [Pixabay](https://pixabay.com) (freesound_community), Pixabay Content License
