## 꼭 알아둘 것

**관리 대상 도메인에 Worker route 를 걸면 안 되나요?**
네. 그 도메인을 DNS only 로 바꾸는 순간 도구 자신이 끊깁니다. `workers.dev` 주소나 Custom Domain 을 쓰세요.

**DNS only 로 바꾸면 뭐가 달라지나요?**
캐시 · WAF · Workers route 를 모두 우회하고 원서버 IP 가 그대로 노출됩니다. 서버 이전이나 장애 대응 같은 상황에서 잠깐 쓰는 상태로 생각하세요.

**SSL 을 Flexible 로 바꿨더니 리다이렉트가 무한 반복돼요.**
원서버가 HTTPS 를 강제하고 있으면 Flexible(Cloudflare→원서버 HTTP)과 충돌해 루프가 생깁니다. Full 이상으로 쓰거나 원서버의 강제 리다이렉트를 끄세요.

**캐시 규칙의 설명 문자열을 바꿔도 되나요?**
`src/core.js` 의 `CACHE_RULE_DESC` 는 도구가 자기 규칙을 찾는 열쇠입니다. 규칙을 걸어 둔 뒤에 바꾸면 예전 규칙을 못 찾고 새 규칙을 하나 더 만들게 됩니다.

**IP 분류(위험/애매/안전) 기준이 우리 서버와 안 맞아요.**
기본 분류는 ASP/IIS 원서버를 가정합니다 (예: PHP 확장자 요청은 위험). 다른 스택이면 IP Rules 화면의 `⚙ 규칙` 에서 기준을 수정하세요.

**로그인 보안은 어떻게 되어 있나요?**
비밀번호 + 사람별 구글 OTP 조합이고, 세션은 12시간입니다. 무차별 대입 방어로 — 로그인은 **IP 당 10분에 10번** 틀리면 잠시 막히고, 한 번 쓴 OTP 코드는 다음 코드로 바뀔 때까지 재사용할 수 없으며, 관리자 확인 코드(추가 · 휴대폰 변경 · 전체 해제)는 **10분에 5번** 틀리면 잠깁니다. OTP 를 사용중지하면 그 사람이 열어 둔 창도 즉시 끊깁니다.

**무료 요금제로 정말 되나요?**
됩니다. Workers 하루 10만 요청, KV 쓰기 하루 1,000회, 요청 1건당 외부 호출 50회 한도 안에서 돌도록 만들어져 있습니다 (도메인 5개씩 끊어 처리하는 이유).

## 문제가 생겼을 때

**캐시규칙 · Tiered · Smart 값이 `···` 로만 나와요.**
아직 안 읽었거나 토큰 권한이 없는 경우입니다. 상단 `설정 다시 읽기` 를 눌러 보고, 그래도 안 되면 토큰에 `Zone Settings · Edit` / `Cache Rules · Edit` 권한이 있는지 확인하세요.

**작업 중 "Cloudflare API 한도" 메시지가 나와요.**
Cloudflare 는 사용자당 5분에 1,200회 호출 한도가 있습니다. 도구가 알아서 멈추고 알려주니 잠시 뒤 이어서 하면 됩니다. 대시보드나 다른 자동화와 한도를 나눠 쓴다면 설정의 `5분 호출 상한` 을 낮추세요.

**비밀번호(접두어)를 잊었어요.**
시크릿을 다시 넣으면 됩니다: 소스 폴더에서 `npx wrangler secret put PASSWORD_PREFIX` (setup.mjs 설치면 `--config wrangler.setup.jsonc` 추가).

**관리자 휴대폰을 잃어버려서 OTP 를 못 넣어요.**
KV 에서 OTP 목록을 지우면 비밀번호만으로 로그인하는 상태로 돌아갑니다. 소스 폴더에서:

```bash
npx wrangler kv key delete otp:devices --binding BDM_KV --remote
```

(setup.mjs 설치면 `--config wrangler.setup.jsonc` 추가.) 로그인한 뒤 2단계 인증을 다시 등록하세요.

**Cloudflare 장애로 Workers 가 안 열려요.**
같은 화면을 내 PC 에서 띄울 수 있습니다: `config.example.json` 을 `config.json` 으로 복사해 토큰을 넣고 `node server.mjs` → `http://127.0.0.1:8790`. 로컬 데이터(`data/`)는 Workers 의 KV 와 공유되지 않습니다.
