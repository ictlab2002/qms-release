# qms-release

QMachineStudio(QMS) 업데이트 파일을 배포하는 전용 저장소입니다.

- 소스 코드는 없습니다. **Releases** 에 버전별 업데이트 zip 만 올라갑니다.
- 릴리스는 사내 배포 도구(QmsPublisher)가 자동으로 만들고 정리합니다. 손으로 릴리스나 파일을 올리거나 지우지 마세요.
  - 태그 : `v<버전>` (예: `v4.1.53`)
  - 파일 : `QMachineStudio_v<버전>_<yyyyMMdd_HHmm>.zip`
  - 오래된 릴리스는 최근 몇 개만 남기고 배포 도구가 지웁니다.
- 현장의 QMS 는 업데이트 서버에 있는 **서명한 업데이트 정보**를 보고 이 파일을 받습니다.
  받은 뒤에는 크기와 SHA-256 을 서명한 정보와 대조하므로, 이 저장소의 파일만 바꿔서는 현장에 설치되지 않습니다.

---

This repository only hosts QMachineStudio update packages as GitHub Release assets.
Releases are created and cleaned up automatically by the internal publishing tool. Please do not edit them by hand.
