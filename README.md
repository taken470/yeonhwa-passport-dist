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

릴리즈에 새 `.zip` 을 올린 뒤 `control.json` 의 값을 바꿉니다.

- `latest_version`: 새 버전 (예: `"2.19"`)
- `notes`: 업데이트 창에 보여 줄 설명
- `downloads.mac_arm64.url` / `sha256`: 새 `.zip` 주소와 sha256

앱 화면 오른쪽 위 **[업데이트 확인]** → **[지금 업데이트]** 를 누르면 내려받아 스스로 교체합니다.
