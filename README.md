# qms-release

QMachineStudio(QMS) 업데이트 파일을 배포하는 전용 저장소입니다.

- 소스 코드는 없습니다. 아래 두 가지만 있습니다.
  - **Releases** : 버전별 업데이트 zip
  - **`QMachineStudio.json`** (`main` 브랜치) : 서명한 업데이트 정보 — 지금 받을 버전 · zip 주소 · 크기 · SHA-256
- 둘 다 사내 배포 도구(QmsPublisher)가 자동으로 올리고 정리합니다. 손으로 릴리스·파일·json 을 올리거나 고치거나 지우지 마세요.
  - 태그 : `v<버전>` (예: `v4.1.53`)
  - 파일 : `QMachineStudio_v<버전>_<yyyyMMdd_HHmm>.zip`
  - json : 배포할 때마다 배포 도구가 `main` 에 커밋합니다. 그래서 `main` 에는 브랜치 보호(직접 커밋 금지)를 걸지 않습니다.
  - 오래된 릴리스는 최근 몇 개만 남기고 배포 도구가 지웁니다.
- 현장의 QMS(4.1.53 이상)는 아래 주소에서 업데이트 정보를 읽고, 그 정보가 가리키는 zip 을 받습니다.
  `https://raw.githubusercontent.com/ictlab2002/qms-release/main/QMachineStudio.json`
  - 업데이트 정보는 서명되어 있고, 받은 zip 은 크기와 SHA-256 을 그 정보와 대조합니다. 그래서 이 저장소의 파일만 바꿔서는 현장에 설치되지 않습니다.
  - raw 주소는 GitHub 가 몇 분 캐시하므로, 배포 직후 현장에 새 버전이 보이기까지 조금 걸릴 수 있습니다.
  - 4.1.53 보다 옛 QMS 는 예전 서버(회사 웹사이트)의 정보를 봅니다. 한 번은 손으로 업데이트해야 이 저장소에서 받습니다.

---

This repository only hosts QMachineStudio updates:
GitHub Release assets (update zip files) and the signed update info `QMachineStudio.json` on the `main` branch.
QMS (4.1.53 or later) reads `https://raw.githubusercontent.com/ictlab2002/qms-release/main/QMachineStudio.json`.
Both are created, committed and cleaned up automatically by the internal publishing tool. Please do not edit them by hand.
