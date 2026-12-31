[简体中文](README.md) · [English](README.en.md) · [日本語](README.ja.md) · **한국어** · [Español](README.es.md) · [Русский](README.ru.md) · [Português](README.pt.md)

## 안녕하세요, speruu입니다 👋

혼자서 AI 팀 하나를 돌리고 있습니다.

평소에는 디자인 일을 하고, 반복되는 작업을 어떻게 AI에게 넘길지 고민하는 걸 좋아합니다. 최근에는 Windows에서 DS Bot으로 멀티 에이전트 팀을 꾸려 코드 작성, 기획 검토, 허점 찾기, 테스트, 이미지 생성을 나눠 맡기고 있습니다. 저는 요구사항을 정하고 결정하며, 마음에 들지 않는 부분은 되돌려 다시 시킵니다.

지금은 "한 사람 + AI로 제품 하나를 어디까지 만들 수 있을까"를 실험하는 중입니다.

## 🚀 요즘 만드는 것

### 인피니트 캔버스 · Infinite Canvas

[![DSB Stars](https://img.shields.io/github/stars/speruu/dsb-canvas?style=flat-square&logo=github&label=DSB%20Stars)](https://github.com/speruu/dsb-canvas)
[![DSH Stars](https://img.shields.io/github/stars/speruu/dsh-dsbcanvas?style=flat-square&logo=github&label=DSH%20Stars)](https://github.com/speruu/dsh-dsbcanvas)
[![Build](https://img.shields.io/github/actions/workflow/status/speruu/dsb-canvas/ci.yml?style=flat-square&logo=githubactions&label=Build)](https://github.com/speruu/dsb-canvas/actions)
[![License](https://img.shields.io/github/license/speruu/dsb-canvas?style=flat-square)](https://github.com/speruu/dsb-canvas/blob/main/LICENSE)

처음에는 상품 이미지와 상세 페이지를 만들 때 앱을 오가고, 같은 참고 이미지를 다시 올리고, 프롬프트를 다시 치는 일을 줄이려던 것뿐이었습니다.

그러다 점점 늘어나 어느새 AI 제작 워크벤치가 되었습니다.

![캔버스: 네 가지 향수 패키지 이미지를 나란히 비교하고 아래에 공통 기획 문구를 둔 화면](https://raw.githubusercontent.com/speruu/dsb-canvas/main/docs/assets/canvas.png)

*데모는 합성 테스트 자료를 사용했고 생성 서비스는 호출하지 않았습니다.*

- **인피니트 캔버스** · 소재 정리, 자유 배치, 이미지 편집, 일괄 레이아웃
- **노드 워크플로** · 문구, 이미지, 영상, 오디오를 연결해 작업을 일괄 실행
- **AI 이미지** · 다중 이미지 참조, 아웃페인팅, 리스타일, 부분 보호, 고해상도 생성
- **영상 제작** · 첫/마지막 프레임, 다중 참조, 독립 녹음, 스토리보드 편집과 내보내기
- **모델 센터** · 사용자 채널, 모델 관리, 가격 동기화, 비용 추정

핵심 소스는 하나, 호스트는 둘. 패키지는 따로 배포하고 프로젝트는 호스트 사이를 옮길 수 있습니다.

| 호스트 | 저장소 |
| --- | --- |
| DS Bot | [dsb-canvas](https://github.com/speruu/dsb-canvas) |
| DeepSeek Harness | [dsh-dsbcanvas](https://github.com/speruu/dsh-dsbcanvas) |

계속 다듬는 중입니다. 커머스, 사진, 일러스트, 영상, 미디어 하시는 분들께 쓸모 있으면 좋겠습니다.

이슈는 환영합니다. 특히 제가 겪지 못한, 생각지 못한 요구가 반갑습니다.

## 🛠️ 해본 것들

- DS Bot / DSH 플러그인 개발과 듀얼 호스트 대응
- 멀티 에이전트 분업, 장기 기억, 토큰 비용 관리
- 멀티모달 모델 연동, 이미지·영상·오디오 24종 인터페이스 템플릿
- 대용량 소재 처리, 비동기 생성 큐, 오류 복구, 중복 과금 방지
- AI 보조 개발, 자동 테스트, GitHub Actions

DS Bot과 DeepSeek Harness의 Issues/Discussions에서 설정 질문에 답하기도 합니다. speruu라는 ID를 보면 저입니다.

## 🧰 쓰는 도구

![Windows](https://img.shields.io/badge/Windows-0078D4?style=flat-square&logo=windows&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Codex](https://img.shields.io/badge/Codex-111111?style=flat-square)
![DS Bot](https://img.shields.io/badge/DS_Bot-536DFE?style=flat-square)
![DSH](https://img.shields.io/badge/DSH-405DE6?style=flat-square)

## ☕ 쓰는 모델 경로

이 팀은 주로 **ModelGo** 위에서 돌아갑니다. API 키 하나로 Claude, GPT, Grok, DeepSeek, Gemini 등을 붙일 수 있어 모델마다 다른 플랫폼을 오갈 필요가 없습니다.

어디를 쓰는지 묻는 분이 있어 여기에 모아 둡니다.

👉 [ModelGo · 초대 링크](https://console.modelgo.ai/signup?aff=KA28DST9)

서드파티 중계 서비스는 원래 조금씩 충전해서 씁니다. 이 링크로 가입하면 개설과 첫 충전에 이벤트가 있고, 자세한 조건은 플랫폼의 현재 안내를 확인하시면 됩니다. 필요에 맞게 고르시면 됩니다.

인피니트 캔버스는 다른 호환 채널도 지원하며 이 서비스에 묶여 있지 않습니다.

---

<sub>제가 쓰기 편한 것들을 겸사겸사 오픈소스로 풀고 있습니다. 아직 만지는 중입니다.</sub>