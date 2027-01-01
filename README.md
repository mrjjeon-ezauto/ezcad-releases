# EZCAD 설치파일

윈도우·맥·리눅스용 EZCAD 설치파일을 받는 곳입니다. 소스코드는 비공개 저장소에 있습니다.
설치 후에는 앱을 실행할 때마다 새 버전을 확인하고 자동으로 업데이트합니다.

## 최신 버전 받기
`releases/` 폴더에서 가장 높은 버전 폴더를 열고 아래 파일을 받으세요. (최신 버전 번호는 `latest.json`에 있습니다.)

- **윈도우**: `EZCAD_x.y.z_x64-setup.exe` 실행. 설치할 때 바탕화면 바로가기가 만들어집니다.
  "Windows의 PC 보호" 창이 뜨면 "추가 정보" → "실행".
  "스마트 앱 컨트롤"이 막으면 **Windows 보안 → 앱 및 브라우저 컨트롤 → 스마트 앱 컨트롤 설정 → 끔**으로 바꾼 뒤 다시 실행.
  (끄면 모르는 프로그램을 막아 주는 보호가 모두 꺼지고, Windows 버전에 따라 다시 켜지 못할 수 있습니다.)
- **맥**: `EZCAD_x.y.z_universal.dmg` 열고 EZCAD를 응용 프로그램 폴더로 끌어 넣기.
  처음 실행할 때 막히면 Finder에서 EZCAD를 **우클릭 → 열기**.
  "손상되었기 때문에 열 수 없습니다"가 뜨면 터미널에서 `xattr -cr /Applications/EZCAD.app` 실행 후 다시 열기.
- **리눅스** (EZRUN, EZOS, 그 밖의 Debian 13, 인텔·AMD 64비트): `EZCAD_x.y.z_linux-setup.run` 을 받은 폴더에서 터미널을 열고 `bash EZCAD_x.y.z_linux-setup.run`.
  필요한 것이 모두 들어 있어 인터넷 없이 설치됩니다. (`.deb` 는 자동 업데이트용입니다.)

## DWG 저장
DWG로 저장하려면 무료 [ODA File Converter](https://www.opendesign.com/guestfiles/oda_file_converter)를 한 번 설치하세요.
DWG/DXF/PDF 열기와 DXF·PDF 저장은 별도 설치 없이 됩니다.
