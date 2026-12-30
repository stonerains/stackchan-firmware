# stackchan-firmware

M5Stack StackChan (ESP32-S3) Muse 펌웨어의 Wi-Fi 자동 업데이트용 공개 저장소입니다.

- `manifest.json` — 기기가 6시간마다(그리고 켜진 뒤 1분쯤 지나 한 번) 확인하는 파일.
  `version`이 기기 버전보다 높으면 `url`의 펌웨어를 받아 반대쪽 OTA 슬롯에 설치하고 재시작합니다.
- 펌웨어 바이너리는 GitHub Releases에 올립니다. 소스나 토큰은 여기에 없습니다.

## 새 버전 올리는 순서

1. 펌웨어 소스에서 `esp32/version.txt`를 올립니다 (예: 1.1.0 → 1.2.0).
2. 빌드한 `muse-gadget.bin`을 `stackchan-app.bin`으로 릴리스에 올립니다.
   태그는 `v1.2.0` 형식.
3. `manifest.json`의 `version`과 `url`을 새 릴리스로 바꿔 main에 커밋합니다.
   (manifest를 바꾸는 순간부터 기기들이 업데이트를 시작합니다.)
4. 잘못 올렸으면 manifest를 이전 버전으로 되돌리면 됩니다. 이미 업데이트한
   기기는 버전이 같거나 낮아 다시 설치하지 않습니다. 설치에 실패하거나 새
   펌웨어가 정상 동작하지 않으면 기기는 기존 버전으로 자동 복구됩니다.
