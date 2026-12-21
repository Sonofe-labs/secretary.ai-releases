# secretary.ai

데스크톱에서 실행하는 AI 비서입니다.

이 저장소는 **설치 파일과 업데이트 파일을 배포하는 곳**입니다. 소스 코드는 들어 있지 않습니다.

## 내려받기

- [최신 버전 내려받기](https://github.com/Sonofe-labs/secretary.ai-releases/releases/latest)
- [소개 페이지](https://sonofe.com/secretary)

`secretary.ai-Setup-x.y.z.exe` 파일 하나만 받으면 됩니다. 나머지 파일은 앱이 업데이트할 때 사용합니다.

## 주요 기능

- 비서와 대화하기
- 비서의 말투(페르소나)와 프로필 이미지 바꾸기
- 지난 대화를 정리해 기억하고 이어서 대화하기
- 앱을 켤 때 새 버전 확인과 업데이트

## 시작하기

1. 설치 파일을 내려받아 실행합니다.
2. 설정에서 사용할 AI를 고릅니다. (Claude, OpenAI, 로컬 모델)
3. Claude나 OpenAI를 쓰려면 본인의 API 키를 등록합니다. 사용 요금은 해당 서비스에서 청구됩니다.
4. 비서와 대화를 시작합니다.

## 설치할 때 Windows 경고가 나오는 경우

설치 파일에 코드 서명 인증서가 없어 "Windows의 PC 보호" 화면이 나올 수 있습니다.
**추가 정보 → 실행**을 누르면 설치됩니다.

파일이 원본인지 확인하려면 릴리스 설명의 SHA-256 값과 비교해 주세요.

```powershell
Get-FileHash .\secretary.ai-Setup-1.0.0.exe -Algorithm SHA256
```

## 데이터 보관

- 대화 기록, 기억, 설정은 사용 중인 PC에 저장됩니다.
- API 키는 Windows의 암호화 기능으로 암호화해 저장합니다.
- Claude나 OpenAI를 사용하면 대화 내용이 답변을 만들기 위해 해당 서비스로 전송됩니다.
