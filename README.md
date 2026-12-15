# EZCAD 설치파일

윈도우·맥용 EZCAD 설치파일을 받는 곳입니다. 소스코드는 비공개 저장소에 있습니다.
설치 후에는 앱을 실행할 때마다 새 버전을 확인하고 자동으로 업데이트합니다.

## 최신 버전 받기
`releases/` 폴더에서 가장 높은 버전 폴더를 열고 아래 파일을 받으세요. (최신 버전 번호는 `latest.json`에 있습니다.)

- **윈도우**: `EZCAD_x.y.z_x64-setup.exe` 실행. 설치할 때 바탕화면 바로가기가 만들어집니다.
  "Windows의 PC 보호" 창이 뜨면 "추가 정보" → "실행".
- **맥**: `EZCAD_x.y.z_universal.dmg` 열고 EZCAD를 응용 프로그램 폴더로 끌어 넣기.
  처음 실행할 때 막히면 Finder에서 EZCAD를 **우클릭 → 열기**.
  "손상되었기 때문에 열 수 없습니다"가 뜨면 터미널에서 `xattr -cr /Applications/EZCAD.app` 실행 후 다시 열기.

## DWG 저장
DWG로 저장하려면 무료 [ODA File Converter](https://www.opendesign.com/guestfiles/oda_file_converter)를 한 번 설치하세요.
DWG/DXF/PDF 열기와 DXF·PDF 저장은 별도 설치 없이 됩니다.
