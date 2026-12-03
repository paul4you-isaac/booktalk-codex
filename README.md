# 북토크 · Codex 로컬 플러그인

인터넷 서점 링크로 책을 확인하고 별도 브라우저에서 한국어 음성 북토크를 진행합니다. 진행자는 제목과 저자, 결말을 뺀 소설의 중심 갈등이나 비소설의 주요 내용을 먼저 읽습니다. 북토크를 마치면 사용자의 첫인상과 말투를 반영한 페이스북용 서평과 양쪽 음성이 담긴 녹음을 저장합니다. Codex 대화에서 첨부 EPUB의 근거 구절을 찾고, 완성한 서평을 수채화 카드뉴스나 한국어 낭독 MP3로 만들 수도 있습니다.

## 설치

Node.js 24 이상, Codex 플러그인을 지원하는 데스크톱 앱, 마이크와 AudioWorklet을 지원하는 브라우저가 필요합니다. 현재 버전은 Chromium 계열 브라우저를 기준으로 구현했습니다.

1. 저장소를 복제하거나 배포 ZIP을 푼 뒤, 이 README가 있는 폴더에서 마켓플레이스를 등록합니다.

   ```sh
   codex plugin marketplace add "$PWD"
   ```

2. 데스크톱 앱을 다시 열고, 플러그인 디렉터리의 **북토크 로컬 플러그인**에서 **booktalk**를 설치합니다.
3. 현재 작업 폴더에서 음성 서비스를 시작합니다. API 키는 서버 프로세스의 환경 변수로 전달하며, 브라우저에는 전달하지 않습니다. 기존에 키 없이 실행했다면 아래의 종료 명령을 먼저 사용합니다.

   ```bash
   read -rsp 'OpenAI API key: ' OPENAI_API_KEY
   export OPENAI_API_KEY
   printf '\n'
   node plugins/booktalk/app/cli.mjs launch --workspace "$PWD"
   unset OPENAI_API_KEY
   ```

4. Codex 대화에서 `@booktalk`을 선택하고 서점 링크와 함께 음성 북토크를 열어 달라고 합니다. 로컬 작업 환경에서 기본 브라우저가 열립니다. Codex에서 브라우저를 열 수 없는 경우에는 같은 컴퓨터에서 표시된 링크를 사용합니다.

등록 없이 화면만 사용하려면 다음 명령을 실행합니다. `--open`을 생략하면 주소만 표시합니다.

```sh
node plugins/booktalk/app/cli.mjs launch --workspace "$PWD" --open
```

## 사용 흐름

- 알라딘, 예스24, 교보문고 상품 링크의 공개 정보를 우선 확인합니다. 소개가 부족하면 공개 웹 검색으로 다른 서점이나 출판사의 책 소개를 찾습니다. 같은 책인지 확실하지 않으면 후보를 고르거나 책 정보를 직접 입력할 수 있습니다.
- **브리핑 듣기**를 누른 뒤 **말하기**로 답을 녹음하고 **말하기 끝내기**를 누릅니다. 진행자 음성은 AI가 생성하며, 한국어 답변은 OpenAI API에서 전사합니다. 마이크를 사용할 수 없으면 텍스트로 답할 수 있습니다.
- “이제 서평 써줘”라고 말하거나 **서평 써줘** 버튼을 누르면 그 시점까지의 내용으로 초안을 작성합니다. **글 복사**로 가져간 뒤 페이스북에 직접 게시합니다.
- **책별 기록**에서 같은 책의 날짜별 녹음과 서평을 엽니다. 연결이 끊기면 서버에 이미 도착한 녹음은 **저장된 녹음 복구**로 들을 수 있습니다. 현재 탭에만 남은 녹음과 아직 저장하지 못한 초안은 탭을 유지한 채 연결 후 재시도하세요.

## EPUB 원문과 카드뉴스

이 두 작업은 Codex 대화에서 `@booktalk`을 선택해 요청할 수 있습니다.

- **원문 확인.** EPUB을 첨부하고 찾을 표현이나 기억나는 맥락을 말합니다. Python 3.10 이상을 사용하는 원문 도구가 해당 장과 문단, 짧은 근거 구절을 찾습니다. 실제 책표지 한 장을 추출할 수도 있습니다.
- **카드뉴스 제작.** 완성한 서평을 지정합니다. Codex에서 이미지 생성 기능을 사용할 수 있으면 삽화를 한 장씩 만든 뒤, 로컬 Chromium에서 한글 문구를 배치해 각각 1080×1080 PNG로 출력합니다. 기본 10장이며 기존 연작을 이어갈 경우 시작 번호와 전체 장수를 지정할 수 있습니다. 한글 렌더링에는 시스템 한글 글꼴이 필요합니다.

이미 삽화가 있는 경우 아래 예시로 직접 렌더링할 수 있습니다. 이미지 경로는 계획 파일의 폴더를 기준으로 합니다. 표지를 추가하려면 카드에 `cover` 경로를 지정합니다.

```json
{
  "series": "예시 책 · 서평 2부",
  "start": 11,
  "total": 20,
  "cards": [
    {
      "title": "책이 남긴 질문",
      "lines": ["책을 덮고도 그 질문이 남았다."],
      "art": "art-11.png"
    }
  ]
}
```

```sh
python3 plugins/booktalk/app/epub_reference.py "/경로/책.epub" --find "기억하는 표현"
node plugins/booktalk/app/render_cards.mjs --plan "/경로/plan.json" --out "/경로/카드"
```

## 서평 낭독 MP3

Codex 대화에서 `@booktalk`을 선택하고 “이 원고를 제목부터 끝까지 소리 내어 읽어 주세요”라고 요청합니다. `review-narration` 스킬은 UTF-8 Markdown 또는 텍스트의 순서와 문단을 유지하며 한국어 합성 음성으로 MP3를 만듭니다. 별도 음성 북토크 화면과 독립적으로 작동하며, 설치를 마치면 낭독 자체는 오프라인에서 실행됩니다.

Python 3.10 이상, MP3 인코딩이 가능한 FFmpeg, Piper와 한국어 모델이 필요합니다. 모델의 `.onnx`와 `.onnx.json` 파일은 같은 폴더에 둡니다. 시험에 사용한 모델은 Piper KSS 한국어 음성입니다. [모델 파일과 설정](https://huggingface.co/rhasspy/piper-voices/tree/main/ko/ko_KR/kss/medium)

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install 'piper-tts>=1.4,<2'
python plugins/booktalk/app/narrate_review.py "/경로/서평.md" \
  --model "/경로/ko_KR-kss-medium.onnx" \
  --out "review-narration/서평.mp3"
```

모델 경로를 `BOOKTALK_PIPER_MODEL`에 설정하면 `--model`을 생략할 수 있습니다. 낭독 속도는 `--speed`로 조절하며 1이 모델 기본 속도입니다. 원고와 생성된 MP3는 로컬에 저장됩니다.

## 저장과 서비스

세션마다 작업 폴더의 `booktalk-sessions/<세션 ID>/`에 책 정보와 출처인 `session.json`, 녹음 `booktalk.wav`, 서평 `review.md`를 저장합니다. 진행 중에는 음성 구간을 같은 폴더에 임시로 저장합니다. 대화 텍스트는 화면의 세션 메모리와 OpenAI 처리 요청에 사용합니다. 서평 복사나 녹음 재생에 필요한 로컬 서비스 주소에는 접속 키가 있으며, 해당 컴퓨터에서 개인용으로 사용합니다.

서비스는 루프백 주소에 바인딩됩니다. Codex의 실행 환경과 브라우저가 같은 컴퓨터에 있어야 하며, 원격 Codex 작업의 루프백 주소는 개인 컴퓨터에서 직접 열리지 않습니다. 녹음은 누적 발화 30분까지 WAV로 저장할 수 있습니다. 모델을 교체할 때는 시작 전에 `BOOKTALK_TEXT_MODEL`, `BOOKTALK_VOICE_MODEL`, `BOOKTALK_TRANSCRIBE_MODEL`을 설정합니다.

```sh
node plugins/booktalk/app/cli.mjs stop --workspace "$PWD"
npm --prefix plugins/booktalk test
python3 -m unittest discover -s plugins/booktalk/test -p '*_test.py'
```

공식 참고 문서는 [Codex 플러그인 패키징](https://developers.openai.com/plugins/build/plugins), [Responses 웹 검색](https://developers.openai.com/api/docs/guides/tools-web-search), [Realtime 대화](https://developers.openai.com/api/docs/guides/realtime-conversations), [음성 전사](https://developers.openai.com/api/reference/resources/audio)입니다.
