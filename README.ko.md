[简体中文](README.md) · [English](README.en.md) · [日本語](README.ja.md) · **한국어** · [Español](README.es.md) · [Русский](README.ru.md) · [Português](README.pt.md)

### 안녕하세요, speruu 입니다

혼자서 AI 팀 하나를 굴리고 있습니다.

- Windows 에서 **DS Bot** 운영: 총괄하는 메인 Bot 1개 + 실행 Bot 7개(코딩, 설계 검토, 제 결과물에서 허점 찾기, 이미지 생성). 모두 같은 모델 경로를 씁니다
- 자주 막히는 곳은 **모델 제공자 연결** 과 **플러그인 로딩** 두 가지. 막히면 기록해 둡니다
- DS Bot / deepseek-harness 의 issue 와 discussion 에서 설정 관련 질문에 답하고 있습니다

**도움이 될 만한 것**

- DS Bot 을 어떤 OpenAI 호환 제공자에도 연결: provider 세 줄, `/v1` 함정, 키를 어디에 두는지
- 모델 id 와 `contextWindow` 가 어긋날 때의 원인 구분
- 0.4.x 에서 플러그인 UI 가 안 뜨는 이유 (`dsBot.ui` 와 예전 `dsh.client` 의 차이)

---

**제가 쓰는 모델 경로**: ModelGo. OpenAI 호환 중계로, 키 하나로 Claude / GPT / Grok / DeepSeek / Gemini 를 씁니다.

써 보시려면 이 초대 링크를 쓰시면 됩니다. 가입 후 충전하면 제게 약간의 크레딧이 들어가지만 **가격은 그대로**입니다. 원하지 않으시면 URL 에서 `?aff=` 만 지우시면 됩니다:

https://console.modelgo.ai/signup?aff=KA28DST9

(초대 코드 `KA28DST9`, 가입 시 $0.5, 첫 충전 시 추가 보너스)

> 3주 넘게 끊긴 적 없습니다. 이런 서드파티 경로는 소액씩 자주 충전하는 편입니다—문제가 있어서가 아니라 습관입니다.
