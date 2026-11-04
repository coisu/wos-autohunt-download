# WOS 괴수사냥봇 다운로드
 
Whiteout Survival에서 **빙원 괴수 집결**을 자동으로 반복해 주는 프로그램 **WOS 괴수사냥봇**의 배포용 저장소입니다. 이 저장소에는 소스 코드가 없으며, 완성된 앱만 [Releases](../../releases)에 올라옵니다.
 
## 다운로드
 
[Releases](../../releases)에서 가장 최근 버전(예: `beast-v1.0`)을 열고, 내 컴퓨터에 맞는 파일 **하나만** 받아 주세요.
 
| 내 컴퓨터 | 받을 파일 |
|---|---|
| Apple Silicon Mac (M1 ~ M4) | `WOS-beast-mac-apple.zip` |
| Intel Mac | `WOS-beast-mac-intel.zip` |
| Windows | `WOS-beast-windows.zip` |
 
> 내 Mac 종류 확인: 화면 왼쪽 위  메뉴 → **이 Mac에 관하여** → "칩"이 Apple M1~M4면 Apple Silicon, "프로세서"가 Intel이면 Intel Mac입니다.
 
## Mac: 처음 실행하기 (잠금 해제)
 
앱에 Apple 서명이 없어서 처음에는 "확인되지 않은 개발자" 또는 "손상되었기 때문에 열 수 없습니다" 경고가 나옵니다. 악성 코드가 아니며, 아래 명령어로 한 번만 잠금을 풀면 됩니다.
 
1. 받은 zip을 더블클릭해 압축을 풉니다. `WOSBeastHunt.app`이 생깁니다.
2. 앱을 **응용 프로그램(Applications)** 폴더로 옮깁니다. (다른 곳에 두셔도 되지만 아래 명령어의 경로를 맞춰 주셔야 합니다.)
3. **터미널**을 엽니다. (Spotlight `⌘ + Space` → "터미널" 입력)
4. 아래 명령어를 복사해 붙여 넣고 Enter를 누릅니다.
```bash
   xattr -dr com.apple.quarantine /Applications/WOSBeastHunt.app
```
 
   다운로드 폴더에 그대로 두었다면:
 
```bash
   xattr -dr com.apple.quarantine ~/Downloads/WOSBeastHunt.app
```
 
   경로가 헷갈리면 `xattr -dr com.apple.quarantine ` 까지 입력하고(마지막에 띄어쓰기 한 칸) 앱 아이콘을 터미널 창으로 끌어다 놓은 뒤 Enter를 누르셔도 됩니다.
5. 이제 앱을 더블클릭해 열어 주세요. 아무 메시지 없이 다음 줄로 넘어갔다면 정상입니다.
