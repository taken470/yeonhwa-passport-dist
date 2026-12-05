# 연화사진관 사진 규격 변환기 — 배포 저장소

설치형 앱이 스스로 확인하는 **제어 파일**과 **설치 파일**이 있는 곳입니다.

- `control.json` — 원격 잠금(킬스위치)·업데이트 안내. 앱은 열릴 때와 변환을 시작할 때
  `https://raw.githubusercontent.com/taken470/yeonhwa-passport-dist/main/control.json` 을 읽습니다.
- [Releases](../../releases) — `.dmg`(설치용)와 `.zip`(자동 업데이트용)·`sha256.txt`.

## 잠그고 풀기 (GitHub 웹에서 30초)

1. `control.json` 파일을 엽니다 → 오른쪽 위 연필(Edit).
2. 한 줄만 바꿉니다.
   - 잠그기: `"enabled": true` → `"enabled": false`
   - 풀기: `"enabled": false` → `"enabled": true`
3. 아래 **Commit changes** 를 누릅니다.
4. 이미 켜져 있는 앱은 10분 안에(또는 앱을 다시 열 때/변환을 시작할 때) 바뀐 값을 읽습니다.

`"locked_message"` 를 고치면 잠금 화면에 그 문구가 그대로 나옵니다.

## 새 버전 알리기

릴리즈에 새 `.zip` 을 올린 뒤 `control.json` 의 값을 바꿉니다. (현재 최신 v2.18.16)

- `latest_version`: 새 버전 (예: `"2.18.3"`)
- `notes`: 업데이트 창에 보여 줄 설명
- `downloads.mac_arm64.url` / `sha256`: 새 `.zip` 주소와 sha256

앱 화면 오른쪽 위 **[업데이트 확인]** → **[지금 업데이트]** 를 누르면 내려받아 스스로 교체합니다.

## 최신 설치 파일 (v2.18.16)

- 앱 전체가 든 zip — 이 저장소의 최신 Release 자산을 받으시면 됩니다:
  `releases/download/v2.18.16/yeonhwa-passport-v2.18.16-mac-arm64.zip` (약 60MB).
  압축을 풀면 `연화사진관 사진규격 변환기.app` 이 나옵니다. Applications 폴더로 옮겨 더블클릭.
- 같은 앱을 설치 창(.dmg)으로 담은 파일은 비공개 저장소
  `taken470/yeonhwa-passport-app` 의 Releases(v2.18.16)에 있습니다.
- 예전 판(v2.18.9 이하 zip)은 `releases/` 아래에 그대로 남겨 두었습니다.
- `sha256.txt` 로 파일이 원본과 같은지 확인할 수 있습니다.

> zip 을 만든 뒤 이름을 바꾸지 마세요. `control.json` 의 `downloads.mac_arm64.url` 이
> 이 파일을 가리킵니다(앱의 [지금 업데이트]가 내려받는 곳).
