# 캡처 이미지 배치 가이드

아래 폴더에 마스킹된 캡처를 넣는다.

- `n8n/` — n8n 워크플로우 구성 화면 (전체 캔버스, 주요 노드 설정)
- `make/` — Make 시나리오 구성 화면 (전체 흐름, 주요 모듈 설정, Router 분기)
- `results/` — 실행 결과 (Discord "생성"·"갱신" 알림, Run once 실행 화면, Notion DB 기록)

## 커밋 전 마스킹 체크리스트 (필수)

공개 저장소에 올리기 전, 각 이미지에서 아래가 보이지 않는지 확인한다.

- [ ] **Discord 웹훅 URL** (`discord.com/api/webhooks/...`) — HTTP 모듈 화면에 노출되기 쉬움. 반드시 가림.
- [ ] Notion 토큰 / Integration Secret (`Bearer ...`, `secret_...`, `ntn_...`)
- [ ] Groq API Key (`gsk_...`)
- [ ] Notion Database ID (식별자이나 노출 최소화 권장)
- [ ] 계정 이메일

노출된 웹훅·토큰이 캡처에 있었다면, 가리는 것으로 끝내지 말고 **해당 웹훅/토큰을 재발급**해 기존 값을 무효화한다.
