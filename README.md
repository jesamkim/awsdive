# AWSDive

[English](README.en.md)

**ChatGPT의 Skydive처럼 말로 맥을 조작하는 앱입니다. AI 모델은 내 AWS 계정의 Amazon Bedrock에 있는 Claude를 씁니다.**

단축키를 누른 채 말하면 Claude가 알아듣고 답하거나 맥의 앱을 대신 조작합니다. 음성은 내 맥에서 처리하고, 대화 기록도 내 맥에만 저장합니다. 메뉴 막대에 상주하는 macOS 앱입니다.

### [AWSDive 0.7.0 내려받기 (zip, 2.8MB)](https://github.com/jesamkim/awsdive/releases/download/v0.7.0/AWSDive-0.7.0.zip)
Apple Silicon 맥, macOS 26 이상. 내려받은 뒤 [설치 방법](#설치)을 따라 주십시오.

<img src="images/highlight.gif" width="830" alt="단축키를 누른 채 말하면 단계별로 작업하고, 확인을 받은 뒤 Slack 메시지를 보내는 모습">

**소개 영상 (48초, 소리 있음)**: 그림을 누르면 영상 파일(mp4, 9MB)을 내려받습니다.

<a href="https://github.com/jesamkim/awsdive/raw/main/videos/awsdive-ko.mp4"><img src="images/video.jpg" width="640" alt="AWSDive 소개 영상 내려받기"></a>

### 0.7.0: 말로 만드는 PowerPoint 슬라이드
<img src="images/slides.gif" width="720" alt="PowerPoint에 눈 내리는 마을과 트리를 차례로 그리고, 완성한 카드를 슬라이드 쇼로 보여 주는 모습">

"눈 내리는 밤 분위기의 크리스마스 카드를 만들고, 다 되면 슬라이드쇼로 틀어 줘"라고 말하면 구성을 정하고, PowerPoint에 하나씩 그리고, 결과를 보고 고친 뒤 애니메이션까지 넣습니다. 도중에 "눈이 더 펑펑 내리게 해 줘"라고 덧붙이면 멈춘 곳부터 이어서 반영합니다.

**크리스마스 카드 영상 (2분, 소리 있음)**: 그림을 누르면 영상 파일(mp4, 21MB)을 내려받습니다. 실제로는 6분쯤 걸린 작업을 빨리 돌린 것입니다.

<a href="https://github.com/jesamkim/awsdive/raw/main/videos/awsdive-christmas-ko.mp4"><img src="images/christmas.jpg" width="640" alt="AWSDive로 만든 크리스마스 카드 영상 내려받기"></a>

개인이 만든 도구입니다. AWS의 공식 제품이 아니며 OpenAI와도 관련이 없습니다.

## 할 수 있는 일
- **조작**: 버튼을 누르고, 칸을 채우고, 메뉴를 엽니다. 뒤에서 움직이므로 마우스와 앞에 있는 창은 그대로입니다.
- **질문**: 지금 보는 화면에 대해 묻습니다. 묻기만 하면 아무것도 누르지 않습니다.
- **이어 말하기**: "아니, 그거 말고 두 번째 거"처럼 앞의 대화를 이어 갑니다.
- **파일 정리**: 폴더 안의 파일을 찾고, 열고, 옮깁니다. 지우거나 덮어쓰지 않습니다.
- **슬라이드 만들기**: PowerPoint에 새 발표 자료를 만들고 `~/AWSDive` 폴더에 저장합니다. 이미 있는 발표 자료는 건드리지 않습니다.
- **큰 일 맡기기**: 자료를 읽고 문서를 만드는 일은 이 맥에 설치된 Claude Code에 맡기고, 끝나면 알려 줍니다. Claude Code가 없어도 나머지 기능은 모두 쓸 수 있습니다.

말은 한국어와 영어를 섞어 써도 됩니다. 잘못 들린 낱말은 화면과 맥락을 보고 바로잡습니다.

<img src="images/answer.png" width="592" alt="메일을 요약하고 답장할 때 챙길 점을 알려 주는 답변 패널">

## 필요한 것
- Apple Silicon 맥, macOS 26 이상
- Amazon Bedrock에서 Claude를 쓸 수 있는 AWS 계정. AWS 프로필(`~/.aws/config`)이나 Bedrock API 키로 연결합니다. 사용 요금은 그 계정에 청구됩니다.
- 슬라이드를 만들 때만 Microsoft PowerPoint가 필요합니다.

<details><summary>필요한 IAM 권한</summary>

- `bedrock:InvokeModelWithResponseStream`: 모델 호출
- `bedrock:ListInferenceProfiles`: 모델 목록. 없어도 앱에 든 목록으로 쓸 수 있습니다
- `bedrock:CallWithBearerToken`: API 키로 연결할 때만 필요합니다
</details>

## 설치
1. [AWSDive-0.7.0.zip](https://github.com/jesamkim/awsdive/releases/download/v0.7.0/AWSDive-0.7.0.zip)을 내려받아 압축을 풉니다. 다른 버전은 [Releases](https://github.com/jesamkim/awsdive/releases)에 있습니다.
2. `AWSDive.app`을 **응용 프로그램** 폴더로 옮긴 뒤 엽니다. 다운로드 폴더에서 바로 열면 macOS 권한이 제대로 등록되지 않습니다.
3. "Apple은 … 악성 코드가 없음을 확인할 수 없습니다"라는 창이 나오면 **완료**를 누릅니다. 이 앱은 Apple 공증을 받지 않아서 처음 한 번은 직접 허용해야 합니다.
4. **시스템 설정 > 개인정보 보호 및 보안**의 아래쪽에서 AWSDive 옆의 **그래도 열기**를 누르고 앱을 다시 엽니다.

회사가 관리하는 맥에서는 "그래도 열기"가 막혀 있을 수 있습니다. 그런 경우에는 회사의 IT 정책을 따라 주십시오.

내려받은 파일이 원본인지 확인하려면 터미널에서 `shasum -a 256 AWSDive-x.y.z.zip`을 실행해 Release에 적힌 값과 비교합니다.

## 처음 실행
메뉴 막대에 아이콘이 생기고, 다섯 단계를 차례로 안내합니다.

1. **AWS 연결**: AWS 프로필을 고르거나 Bedrock API 키를 넣습니다.
2. **개인정보 안내**: 무엇이 어디로 가는지 확인하고 모델을 고릅니다.
3. **macOS 권한**: 손쉬운 사용, 화면 및 시스템 오디오 녹음, 마이크를 켭니다. 화면 녹음과 마이크는 나중에 켜도 됩니다. 슬라이드를 처음 만들 때는 PowerPoint를 제어해도 되는지 macOS가 한 번 묻습니다.
4. **음성 인식 파일**: 한국어와 영어를 이 맥에서 글자로 바꾸는 Apple의 파일을 받습니다.
5. **시작**: 단축키를 누른 채 "이 화면이 뭐야?"라고 말해 봅니다.

## 쓰는 법
| 동작 | 결과 |
|---|---|
| Control+Shift+Space를 누른 채 말하고 놓기 | 요청을 보냅니다 |
| 같은 단축키를 짧게 누르기 | 글로 입력하는 창을 엽니다 |
| 메뉴 막대 아이콘 누르기 | 창을 열고 닫습니다. 오른쪽 버튼은 메뉴입니다 |
| Esc 두 번 | 하던 일을 바로 멈춥니다 |

이렇게 말해 볼 수 있습니다.

- "이 메일 세 줄로 요약해 줘."
- "아웃룩 열어서 자동 회신 설정이 켜져 있는지 봐 줘."
- "다운로드 폴더에 있는 PDF만 문서 폴더로 옮겨 줘."
- "파워포인트로 팀 송년회 안내 슬라이드 세 장 만들어 줘."
- "슬랙에서 팀 채널에 10분 늦는다고 써 줘. 보내지는 말고."

![말을 듣고, 단계별로 작업하고, 메시지를 보내기 전에 확인 카드를 보여 주는 패널](images/steps.png)

보내기, 삭제, 결제, 제출처럼 되돌리기 어려운 일은 확인 카드가 뜨고, 버튼을 직접 눌러야 실행됩니다. 말로는 승인되지 않습니다.

**YOLO 모드**를 켜면 확인 카드가 저절로 승인됩니다. "켬"은 링크 열기와 누르기, 파일 옮기기 등을 묻지 않고 하지만 보내기, 삭제, 결제, 제출은 계속 확인합니다. "보내기와 삭제까지"는 아무것도 묻지 않으므로 주의해서 쓰십시오.

## 설정
<img src="images/settings-general.png" width="692" alt="설정의 일반. 언어, 말하기 단축키, YOLO 모드를 고릅니다">

| 항목 | 기본값 | 선택할 수 있는 값 |
|---|---|---|
| 언어 | 맥의 언어 | 한국어, English |
| 말하기 단축키 | Control+Shift+Space | 원하는 조합. macOS가 쓰는 조합은 막습니다 |
| 로그인 방식 | AWS 프로필 | AWS 프로필, Bedrock API 키 |
| 경로 | `us.` | `us.`, `global.`, 그 밖에 계정에서 쓸 수 있는 것 |
| 모델 | 처음 실행할 때 고른 것 | Fable, Opus, Sonnet, Haiku 계열 |
| 컨텍스트 | 1M | 1M, 200K |
| 마이크 | 자동 | 연결된 모든 마이크 |

모델이나 로그인을 바꾸면 작은 요청으로 먼저 시험하고, 성공할 때만 저장합니다.

### Bedrock API 키로 연결하기
<img src="images/settings-model.png" width="692" alt="설정의 모델. Bedrock API 키로 로그인하고 연결을 확인한 모습입니다">

Amazon Bedrock 콘솔의 "API keys"에서 키를 만들어 설정의 모델에 붙여 넣습니다. 키는 이 맥의 키체인에 저장됩니다.

- **단기 키를 권합니다.** 만든 리전에서만 쓸 수 있고 최대 12시간 뒤 만료됩니다. 만료되면 새 키로 바꿉니다.
- **장기 키는 권하지 않습니다.** 유출되면 만료되거나 삭제될 때까지 누구나 쓸 수 있습니다.
- AWS 프로필을 쓸 수 있다면 프로필이 더 안전하고, 키를 매번 바꿀 필요도 없습니다.

## 무엇이 어디로 가는지
- **음성**은 이 맥에서 글자로 바뀌고 밖으로 나가지 않습니다. 파일로도 남기지 않습니다.
- **글자와 화면 내용**은 고르신 AWS 계정의 Amazon Bedrock으로만 갑니다. 앱을 만든 사람에게는 아무것도 보내지 않습니다. 앞에 있는 창이나 말씀하신 창만 읽고, 설정에서 창 이미지를 끄거나 읽지 않을 앱을 정할 수 있습니다.
- **30일 보관**: Opus 5.6과 Fable에 보낸 내용은 AWS가 최대 30일 보관합니다. Opus 5.5, Sonnet, Haiku는 대상이 아닙니다.
- **기록**은 이 맥에 7일 동안 남고, 설정에서 끄거나 지울 수 있습니다.
- 암호 관리자, 터미널, 코딩 에이전트 앱은 조작하지 않습니다.

고객 정보나 회사 자료를 보내도 되는지는 소속 회사의 규칙에 따라 직접 판단해 주십시오.

## 업데이트와 삭제
**업데이트**: AWSDive를 종료하고 새 `AWSDive.app`으로 바꿉니다. 설정과 macOS 권한은 그대로 유지됩니다.

**삭제**: 설정의 "로그인할 때 열기"를 끄고 AWSDive를 종료한 뒤 다음을 지웁니다.
- 응용 프로그램 폴더의 `AWSDive.app`
- `~/Library/Application Support/AWSDive` 폴더(설정과 기록)
- API 키를 썼다면 '키체인 접근' 앱의 `AWSDive Bedrock API key` 항목

## 문제가 있을 때
| 증상 | 해결 |
|---|---|
| AWS 로그인이 만료되었다고 나옵니다 | 안내에 나온 명령(예: `aws sso login --profile 이름`)을 터미널에서 실행합니다 |
| Opus 5.6에 데이터 보존 설정이 필요하다고 나옵니다 | 설정에서 Opus 5.5나 Sonnet을 고르거나 계정 관리자와 상의합니다 |
| 권한을 켰는데도 꺼져 있다고 나옵니다 | 시스템 설정의 해당 목록에서 AWSDive를 지우고 다시 추가합니다 |
| PowerPoint를 조작할 권한이 없다고 나옵니다 | 시스템 설정의 개인정보 보호 및 보안 > 자동화에서 AWSDive 아래의 Microsoft PowerPoint를 켭니다 |
| 말소리가 들리지 않는다고 나옵니다 | 설정의 음성에서 마이크를 고르고 "3초 동안 말해 보기"로 시험합니다 |

## 라이선스와 출처
AWSDive는 [MIT License](LICENSE)로 배포합니다.

화면 조작 도구의 일부는 [Freefall](https://github.com/walidboulanouar/freefall)(MIT License, Copyright (c) 2026 Freefall contributors)을 바탕으로 합니다. 전문은 [NOTICE.md](NOTICE.md)와 앱 안의 `Contents/Resources/NOTICE.md`에 있습니다.

Designed by jesamkim
