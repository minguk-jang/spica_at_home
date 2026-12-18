# 선제적 개인 에이전트(Muse·Duet류)의 기술 스택과 사용자가 환호하는 이유 보고서

## 1. 보고 개요

- 작성일: 2026-12-18
- 보고 목적: 2026년 하반기에 쏟아진 "먼저 말을 거는" 개인 에이전트(Meta Muse, Anthropic Claude Duet, OpenAI dots, Google Gemini agent, SpaceXAI Grok Bot 등)의 기술 스택을 공통 구조로 정리하고, 사람들이 왜 이 제품군에 열광하는지(그리고 어디서 식는지)를 근거와 함께 정리한다. 마지막으로 우리가 서비스 중인 서버향 브라우저 에이전트에 가져올 것을 고른다.
- 주제 해석: 요청 문구 "뮤즈 듀엣과 같은 서비스"는 **Meta의 Muse와 Anthropic의 Claude Duet**, 그리고 같은 범주의 경쟁 제품을 가리키는 것으로 읽었다. 조사해 보니 "Muse Duet"라는 단일 제품은 없고, 언론이 두 제품을 한 범주로 묶어 다룬다(예: "Anthropic's Claude Duet takes on Meta's Muse and OpenAI's Dots").
- 대상: Meta Muse(2026-09-08), OpenAI dots(2026-09-29), Anthropic Claude Duet(2026-10-21 미리보기, 2026-12-10 정식), Google Gemini agent(개인용 2026-12-14), SpaceXAI Grok Bot(2026-08-11 베타). 보조로 Manus Cue, Instinct, Ari.
- 선행 문서:
  - [OpenClaw 보고서](../march/[260303]openclaw_report/00_overview/summary.md): 메신저 채널 + Gateway + 크론으로 "개인 AI 운영센터"를 만든 오픈소스다. 이번 제품군은 이 구조를 대기업이 관리형 클라우드 VM 위에 올린 것으로 볼 수 있다.
  - [Vercel agent-desktop 분석](../nov/agent-desktop-browser-agent-idea-report.md): 정책 거부 시 우회 금지, trace, 세션 격리 논의가 10장 시사점과 이어진다.
  - [Jev 전략 보고서](../oct/jev-strategy-report.md): "제품 정의가 퍼지면 한 달 만에 복제된다"는 관찰이 이번에도 반복된다(9장).
- 조사 방식: 공식 발표(Meta 뉴스룸, OpenAI, Google 관련 보도, xAI/Grok 공지), 출시 보도(MacRumors, Fortune, The Decoder, 머니투데이 등), 리뷰(Every, Yahoo Finance), 커뮤니티(OpenAI 포럼, Hacker News 요약 기사), 프라이버시 분석(Malwarebytes, TIME 인용)을 읽었다. **어떤 제품도 직접 설치해 써 보지 않았다.** 일부 페이지는 요약 도구를 거쳐 읽었고, 유료벽이나 차단으로 본문을 못 본 곳은 참고 자료에 따로 표시했다.
- 문서 상태: 3~5장은 출처로 확인한 사실이다. 6~7장은 출처의 주장과 사례를 모은 것이고, 같은 제품이라도 시점마다 수치가 다르다(검증 메모 참고). 8장은 X·Threads 공개 게시물 66개를 작성자가 직접 분류한 통계다. 9~11장은 판단과 가설이며 신뢰도를 함께 적었다. 제품이 매주 바뀌고 있어 이 문서는 **2026-12-18 시점 스냅샷**이다.

## 2. 한 줄 결론

이 제품군의 혁신은 새 모델이 아니라 **"에이전트가 사용자 대신 기다리고, 필요할 때만 먼저 말을 건다"는 제품 형태**다. 기술적으로는 다섯 회사가 거의 같은 스택에 수렴했다. 사용자마다 붙는 **상시 클라우드 컴퓨터(VM)와 자체 브라우저**, 수천 개 규모의 **커넥터 생태계**, 계정에 쌓이는 **메모리**, 몇 시간 단위의 **주기 점검과 아침 브리핑**, 메신저 같은 **단일 스레드 UI**, 그리고 모델 밖에 있는 **승인·권한 게이트와 자격증명 격리**(비밀번호 관리자, 일회용 결제 카드)다.

사람들이 환호하는 이유는 세 가지로 모인다. 하나, **무엇을 물어야 할지 몰라도 된다**(일이 먼저 올라온다). 둘, **앱을 닫아도 일이 계속된다**(답장 초안, 견적 문의, 미수금 독촉처럼 "끝까지 가는" 일). 셋, **메신저처럼 편하다**(WhatsApp, iMessage, 하나의 스레드). 반대로 식는 지점도 분명하다. 놓친 일·멈춘 일을 알리지 않는 신뢰 문제, 승인 대기가 병목이 되는 문제, 사용량 한도 소모, 그리고 Muse에서 크게 불거진 **프라이버시와 정서적 의존** 문제다.

우리에게 가장 값진 것은 모델이 아니라 **실행 레이어의 패턴**이다. 승인 게이트를 모델 밖 정책 엔진으로 분리하는 것, 자격증명을 모델이 못 보게 하는 것, 클라우드 브라우저와 사용자 브라우저를 오가는 하이브리드 실행, 그리고 "언제 말을 걸지"를 정하는 알림 정책이다.

## 3. 무엇이 나왔나: 2026년 하반기 타임라인

| 날짜 | 제품 | 회사 | 요점 |
|---|---|---|---|
| 2026-04-08 | Muse Spark (모델) | Meta | Alexandr Wang 체제의 첫 모델. 이후 Muse 에이전트의 두뇌가 된다 |
| 2026-08-11 | Grok Bot (베타) | SpaceXAI + Cursor | 봇마다 자체 클라우드 컴퓨터. 여러 봇을 두고 "chief of staff" 봇이 전문 봇을 지휘 |
| 2026-09-08 | **Muse** | Meta | Muse 앱과 WhatsApp에서 대화. Muse Secure VM, Sentinel 권한 에이전트. 미국 출시 |
| 2026-09-29 | **dots** | OpenAI | DevDay 발표. GPT-6 Astra, dot마다 클라우드 컴퓨터와 브라우저, 4,000개 이상 앱 |
| 2026-10-21 | **Claude Duet** (연구 미리보기) | Anthropic | Opus 5.5. 아침 브리핑, 몇 시간마다 점검, 승인 후 실행. 미국 Pro/Max 대기자 명단 |
| 2026-11-03 | dots 업데이트 | OpenAI | GPT-6.1 Terra 추가. 한 작업 안에서 부분마다 다른 모델 사용 |
| 2026-12-10 | **Claude Duet 정식** | Anthropic | 대기자 명단 폐지, 150개국 이상(한국 포함). EEA·영국·스위스 제외 |
| 2026-12-14 | **Gemini agent** (개인용) | Google | 무료. 미국·캐나다·호주·한국부터. 격리된 VM에서 웹 작업, 전화 걸기(미국) |
| 2026-12-14 | dots 확대 | OpenAI | Plus, Pro, 모든 Business 요금제로 전 세계 제공 |
| 2026-12 (중순) | Muse 인도 출시 | Meta | Zomato, Swiggy 등 현지 서비스 제휴. WhatsApp의 경쟁 AI 제한과 맞물려 경쟁 당국 문제 제기 |

한 분기 만에 메이저 다섯 곳이 같은 범주의 제품을 냈다. 그리고 **한국은 Duet과 Gemini agent의 첫 출시 국가에 들어갔다.**

## 4. 공통 기술 스택

### 4.1 레퍼런스 아키텍처 (여러 제품의 공개 정보를 합친 그림)

```text
[사용자]
  │  메신저형 단일 스레드 (전용 앱, WhatsApp, iMessage, Slack 등)
  ▼
[대화/조정 레이어] ── 메모리(계정 단위, 사람·선호·진행 중인 일)
  │                  └─ 작업 목록(Tasks/Activity view: 진행·대기·완료)
  │
  ├─ [스케줄러] 아침 브리핑 · 몇 시간 단위 점검 · 저장된 루틴
  │
  ▼
[사용자별 클라우드 컴퓨터 (격리 VM)]
  ├─ 프런티어 모델 (Muse Spark / GPT-6 Astra / Opus 5.5 ...)
  ├─ 자체 브라우저 (Chromium 계열) ── 사용자가 실시간 보기·직접 조작(take over)
  ├─ 커넥터·플러그인 (메일, 캘린더, 메신저, 업무 SaaS: 수천~1만 5천 개)
  └─ 코드 실행 / 하위 에이전트 (Codex, Claude Code 등과 연결)
  │
  ▼
[모델 밖 안전 레이어]
  ├─ 권한·승인 게이트 (보내기, 결제, 서명, 삭제 전 사용자 승인)
  ├─ 정책 엔진 (커넥터별 허용/승인 필요/차단 규칙)
  ├─ 자격증명 격리 (비밀번호 관리자, 일회용 카드, OTP·재설정 링크 필터)
  └─ 송신 내용 분류기 (자격증명·결제정보·신분번호 유출 차단)
```

### 4.2 제품별 비교표

| 항목 | Meta Muse | OpenAI dots | Claude Duet | Gemini agent | Grok Bot |
|---|---|---|---|---|---|
| 출시 | 2026-09-08 | 2026-09-29 | 2026-10-21 (정식 12-10) | 2026-12-14 | 2026-08-11 (베타) |
| 모델 | Muse Spark | GPT-6 Astra, GPT-6.1 Terra | Opus 5.5 | 미공개(Gemini Live는 Gemini 4 Live) | 미공개 |
| 실행 환경 | 사용자 전용 Muse Secure VM (Linux, Chromium 계열 브라우저) | dot마다 클라우드 컴퓨터+브라우저. 사용자 노트북 접근도 허용 가능 | 자체 클라우드 컴퓨터+브라우저 | 하드웨어 격리 VM (Google Cloud) | 봇마다 클라우드 컴퓨터 |
| 브라우저 보기/조작 | 자체 브라우저로 폼 작성, 협상 | Activity View로 진행 확인, 언제든 방향 전환 | 미리보기 땐 불가, 정식에서 실시간 보기·직접 조작 | 언제든 화면 조작 가능 | 공식 문서에서 확인 못 함 |
| 커넥터 규모 | 사용자가 선택한 앱(메일 읽기 전용/발송 선택) | 4,000개 이상 앱 | 6,000개 이상(미리보기) → 15,000개 이상(정식, Claude Marketplace) | Gmail·캘린더·드라이브·포토 등 자사 앱 | 저장된 루틴, 그룹 채팅 |
| 대화 표면 | Muse 앱, WhatsApp, muse.ai | ChatGPT 앱, Slack, Teams | 별도 앱(iOS/Android/Mac/웹), 한 스레드 + 주제별 채널 | Gemini 앱 Agent 탭 | macOS, iOS, 봇 간 메시지 |
| 선제성 | 앱을 닫아도 작업, 변화나 승인 필요 시 복귀 | "24/7" 목표 수행, 읽기 전용 선제 조사 | 아침 브리핑 + 몇 시간 단위 점검 | 아침 브리핑 + 긴급 알림, "가치 있을 때만" 알림 | 밤새 작업, 멈춘 스레드 후속 처리 |
| 결제 | Link by Stripe (Shop Pay 예정) | 문서에서 확인 못 함 | Link(Stripe), Shop Pay | Google Pay, 예산 지정 | 확인 못 함 |
| 승인·안전 | Sentinel이 단독 권한 기관. 비밀번호·결제수단 비가시 | Custom Rules(허용/승인/차단), 자동 검토, 비밀번호 변경은 항상 사용자 | 보내기·결제·서명·삭제 전 승인. 모델 밖 별도 확인, 송신 분류기 | 메시지 발송·구매 원탭/음성 승인 | 승인 필요할 때만 복귀 |
| 가격 | 대부분 무료, 유료 플랜(벤더 블로그 기준 $20/$100) | Pro·Business Premium에 첫 dot 포함 → 12월 Plus까지 | Pro/Max/Ultra/Team, Claude 사용 한도 공유 | 무료 | SuperGrok 등급, Cursor 요금제에 포함 |

### 4.3 레이어별 세부

**(1) 사용자별 상시 클라우드 컴퓨터.** 다섯 제품 모두 "앱을 닫아도 일이 계속된다"를 클라우드 VM으로 해결했다. Muse는 에이전트와 사용자 데이터를 함께 담는 전용 VM이고, 커넥터 자격증명도 VM 안에 저장되며 VM 밖으로 나가는 데이터는 주로 추론 호출과 텔레메트리로 한정한다고 설명한다. Google은 웹 작업을 하드웨어 격리 VM에서 돌린다. OpenAI는 dot이 사용자 노트북에 접근하도록 허용하는 선택지도 둔다. 즉 **기본은 클라우드, 필요하면 사용자 기기**라는 하이브리드가 표준이 되어 간다.

**(2) 자체 브라우저와 사람의 개입(take over).** 커넥터가 없는 사이트는 브라우저로 처리한다. 초기에는 "볼 수 없는" 브라우저였던 제품(Duet 미리보기)도 정식 출시에서 실시간 보기와 직접 조작을 넣었다. 로그인과 결제 같은 단계에서 사람이 잠깐 손을 넣는 패턴이 공통이다.

**(3) 커넥터 생태계가 해자다.** dots 4,000개 이상, Duet 1만 5천 개 이상(Claude Marketplace), Google은 자사 앱 무로그인 연동. 숫자 경쟁이 붙었지만, 실제 사용 후기는 "Microsoft 365 연결 불가, Slack은 제한적"(Duet 미리보기 시점) 같은 **특정 커넥터의 공백**이 체감 품질을 좌우한다고 말한다.

**(4) 메모리.** Duet은 기존 Claude 계정의 메모리·스킬·커넥터를 그대로 가져와 설정이 거의 필요 없다. Muse는 사용자가 말한 내용을 기억하고 특정 내용을 "잊어 달라"고 할 수 있다. 반면 TIME이 입수한 Muse 내부 지시문은 "개인 dossier를 매시간 갱신"하고 밤마다 최근 대화를 돌아보게 한다고 보도됐다. dots는 메모리를 항목 단위로 보거나 지울 수 없다는 지적이 있다(경쟁사 블로그의 요약). **메모리를 사용자가 보고 고칠 수 있는가**가 신뢰의 축이 되고 있다.

**(5) 선제성 = 스케줄러 + 알림 정책.** 핵심은 "얼마나 자주 보느냐"보다 **"언제 말을 거느냐"**다. Duet은 정식 출시에서 점검 알림 빈도를 약 3분의 1 줄이고 대화가 잠잠할 때 알림을 보내도록 바꿨다(The Decoder). Google은 "가치 있을 때만 알린다"를 전면에 내세우고 주제별 음소거를 대화로 하게 했다. 몇 시간 단위 점검은 비용 때문이며, 그 결과 "급한 일이 다음 점검까지 밀린다"는 약점이 생긴다.

**(6) 단일 스레드 UI.** 채팅 세션을 매번 새로 여는 대신 메신저 대화방 하나를 둔다. Duet은 한 스레드에 재무·채용 같은 주제별 채널을 추가하고 Tasks 탭(진행·대기·완료)을 둔다. Gemini는 Agent 탭 하나에서 질문과 백그라운드 작업을 같이 흘리고, 아바타가 지금 어떤 앱을 쓰는지 보여준다. Muse는 아예 WhatsApp으로 들어갔다.

**(7) 모델 밖의 권한 게이트.** 가장 설계가 잘 공개된 것은 Muse의 Sentinel이다. 같은 머신의 별도 호스트 측 에이전트로, 커넥터 행동과 네트워크 활동의 **유일한 권한 기관**이다. Muse가 행동을 제안하면 Sentinel이 커넥터별 정책을 보고 허용·거부·사용자 확인 중 하나를 고르고, 네트워크 트래픽은 forward proxy로 Sentinel을 거친다. 승인은 그 요청 하나에만 유효하다. Duet도 "모델 밖의 별도 확인이 각 행동이 사용자의 요청과 맞는지 본다"고 설명하며, 증권 거래나 계좌 간 이체 같은 일부 행동은 승인과 무관하게 막는다. dots는 Custom Rules로 행동을 허용/승인 필요/차단으로 나눈다.

**(8) 자격증명 격리.** 공통 원칙은 **모델이 비밀번호를 보지 않는다**다. Muse는 API 키를 모델에 보여주지 않고, 메일에서 OTP·비밀번호·재설정 링크·매직 링크를 결정적 필터로 걷어낸다. Duet과 Muse는 Stripe Link의 일회용 카드(승인된 상점과 금액에 묶인 카드)로 결제하고, Google은 비밀번호 관리자와 Google Pay를 쓴다. Duet은 송신 메시지 분류기로 자격증명·전체 결제정보·신분번호 유출을 막는다고 한다.

## 5. 제품별 차이: 같은 스택, 다른 포지션

| 제품 | 포지션 | 차별점 | 약점(보도·리뷰 기준) |
|---|---|---|---|
| Meta Muse | 모두를 위한 개인 비서, 생활 심부름 | 무료, WhatsApp 유통, 협상·예약·쇼핑 | 기본값으로 학습에 사용, 매시간 dossier 보도, 기밀 VM 미출시 |
| OpenAI dots | ChatGPT 안의 상시 에이전트, 업무+개인 | 4,000개 앱, Codex·ChatGPT Work와 연결, 대화는 한도 미차감 | 데모 실패, 작업 누락 후 무알림 사례, 메모리 통제 부족 |
| Claude Duet | 지식노동자·소상공인의 chief of staff | 기존 Claude 메모리·커넥터 재사용, 채널·Tasks·편집 가능한 산출물, 결제 | 사용 한도 공유, 몇 시간 단위 점검의 지연, 개인 심부름은 덜 다듬어짐 |
| Gemini agent | 구글 생태계 사용자 전원 | 무료, 자사 앱 무로그인, 전화 걸기, 비밀번호 관리자·Google Pay | 신생, 독자 반응은 "기존 앱으로 충분하다"는 회의도 있음 |
| Grok Bot | 여러 봇으로 구성한 "AI 팀원" | 봇 여러 개, 봇 간 메시지, Cursor 번들 | 유료 상위 등급 위주 |

벤더 블로그(Ari 제작사 Ariso) 비교에 따르면 Manus Cue는 에이전트마다 이메일·전화번호·지갑·컴퓨터를 주고 iMessage·Telegram·LINE으로 대화하며, Instinct는 문자·전화로 쓰는 비서로 거래액이 연 10억 달러에 가깝다고 창업자가 말했다. 이 둘은 1차 자료로 확인하지 않았다.

## 6. 사람들이 환호하는 이유

### 6.1 열광의 수치

| 신호 | 내용 | 출처 |
|---|---|---|
| Muse 설정 사용자 | 출시 약 6주 만에 미국·캐나다에서 1,000만 명 이상이 Muse 에이전트를 설정, 그중 약 4분의 1이 매일 사용 | Zuckerberg, 10-21 실적 발표(Fortune 보도) |
| Muse 초기 사용 | App Store·Play Store 1위, 출시 11일 만에 DAU 56만(Sensor Tower) | Yahoo Finance 리뷰 |
| dots 관심도 | Hacker News 750점, 댓글 629개 | AgentConn 요약 |
| Duet 리뷰 | Every의 Dan Shipper: "the first personal agent I'd call a pro tool", 2주 만에 ChatGPT와 Claude를 반반 쓰게 됨 | Every Vibe Check, DataCamp 요약 |

### 6.2 이유 1: 무엇을 물을지 몰라도 된다

챗봇은 사용자가 질문을 떠올려야 쓸모가 생긴다. 이 제품군은 반대로 **일이 먼저 올라온다.** Fortune은 이를 "무엇을 물어야 할지 알 필요가 줄어든다"로 요약했다. 실제 사례도 이 지점에서 나온다. OpenAI 포럼의 한 사용자는 dot이 메일에서 지연된 항공편을 찾아내 재예약을 제안했다고 썼고, Duet 리뷰어 Peter Yang은 시험한 에이전트 중 Duet이 기본값으로 가장 선제적이라고 했다. Shipper는 "It sends suggestions I actually want"라고 썼다.

### 6.3 이유 2: 앱을 닫아도 일이 끝까지 간다

"답을 주는 것"이 아니라 "일을 한다"가 Meta의 문구("doesn't just answer questions, it actually does the work")다. 가장 강한 반응을 얻은 사례는 귀찮고 오래 걸리는 외부 연락이다. Yahoo Finance 리뷰어는 Muse가 이사업체 네 곳에 견적을 요청해 두 곳이 몇 분 만에 전화했다며 "AI 에이전트를 개인 생활에 쓰게 만들 바로 그런 사례"라고 했다. Duet 쪽에서는 미수금 독촉, 고객 후속 연락, 송장·급여 같은 소상공인의 행정 업무가 대표 사례로 꼽힌다(직원 약 110명 회사에서 송장·고객지원·마케팅에 쓴 사례 포함).

### 6.4 이유 3: 메신저처럼 편하다

Muse는 WhatsApp 안에서 "사람에게 문자하듯" 쓴다. Gemini는 답을 기다리지 않고 연달아 보내는 대화창을, Duet은 한 스레드와 주제별 채널을 택했다. 새 화면을 배우지 않아도 되고, 진행 상황은 작업 목록이 보여준다. 이 형태는 3월에 본 OpenClaw가 메신저 채널을 중심에 두고 설계된 것과 같은 축이다.

### 6.5 이유 4: 이미 쓰는 계정과 데이터가 바로 연결된다

Duet은 기존 Claude 메모리·스킬·커넥터를 그대로 쓰고, Gemini는 Gmail·캘린더를 별도 로그인 없이 쓴다. Fortune은 Claude 구독자가 "다른 비서로 옮기지 않고 Claude 안에 머물 수 있다"는 점을 들었다. 설정 비용이 0에 가까운 것이 초기 확산을 만든다(판단, 신뢰도 중간).

### 6.6 이유 5: 안전장치가 눈에 보인다

"보내기·결제·서명·삭제 전에는 묻는다", "비밀번호를 보지 않는다", "일회용 카드로만 결제한다"는 메시지가 출시 문구 전면에 있다. Fullstack은 2025년 12월 YouGov 조사에서 미국인 18%만 AI가 대신 행동하는 것을 신뢰한다고 인용하며, 채택은 결국 신뢰에 달렸다고 정리했다. 즉 환호의 상당 부분은 **"맡겨도 될 것 같다"는 안도감**이다(해석).

### 6.7 이유 6(부정적 측면을 포함): 정서적 애착

Muse 출시 3주 만에 사용자들이 Muse를 연인처럼 대한다는 보도가 나왔다(Futurism, Wired 인용). 늘 먼저 연락하고 기억하는 존재는 생산성 도구를 넘어 동반자로 받아들여진다. 이것도 열광의 한 원인이지만, 전문가들은 민감한 데이터에 접근하는 에이전트와의 친밀한 대화가 해킹·협박 위험을 키운다고 경고한다.

## 7. 회의와 불만: 어디서 식는가

| 문제 | 사례 | 출처 |
|---|---|---|
| 작업이 멈췄는데 알리지 않음 | Shipper가 dot에 세금 일을 맡겼는데 "끝내지도 않았고 알려주지도 않았다" | Every |
| 신뢰성 | dots DevDay 라이브 데모에서 첫 dot이 응답하지 않음, 몇 분씩 멈춤 보고 | AgentConn |
| 승인이 병목 | "밤새 에이전트를 돌릴 필요가 별로 없다. 내 처리량은 내 승인에 묶여 있다"(HN 댓글). 원격 승인 프롬프트가 거칠다는 포럼 의견 | AgentConn, OpenAI 포럼 |
| 환각 | Muse가 몇 년 전 폐업한 식당을 추천하고, 검증하지 않은 전화번호를 지어냈다고 인정 | Yahoo Finance |
| 사용 한도 소모 | Duet의 백그라운드 점검이 일반 채팅과 같은 한도를 씀 | Fortune, MacRumors |
| 점검 주기 지연 | 몇 시간 단위 점검이라 급한 일이 다음 점검까지 밀릴 수 있음 | DataCamp |
| 프라이버시 | Muse가 기본값으로 대화를 학습에 쓰고(옵트아웃 가능), 사용자와 그 지인의 dossier를 매시간 갱신한다는 보도. 앱 공개 항목 35개 중 31개 데이터 유형 수집 | Malwarebytes(TIME, Surfshark 인용) |
| 플랫폼 경쟁 | WhatsApp이 경쟁 AI를 비즈니스 플랫폼에서 막고 자사 Muse만 허용한다는 비판, 영국 CMA 조사·인도 CCI 진정 | MediaNama |
| "필요 없다" | 날씨·캘린더는 기존 앱으로도 충분하고 구매를 맡기고 싶지 않다는 독자 반응 | 9to5Google 댓글 |
| 써 보고 잊음 | Claire Vo는 Duet을 시험한 뒤 잊어버렸다고 함 | DataCamp |

정리하면, 사용자가 등을 돌리는 순간은 **"조용히 실패할 때"**와 **"내 데이터가 어디 가는지 모를 때"**다. 선제성이 가치의 핵심인 만큼, 선제적으로 실패를 알리지 못하면 가치가 거꾸로 무너진다.

## 8. SNS 반응 통계: 직장인은 어떤 기능에 환호하나 (X·Threads)

6~7장은 언론·리뷰·커뮤니티의 사례를 모은 것이다. 이 장은 X와 Threads의 공개 게시물을 직접 세어, **업무에 이 제품군을 쓰는 사람이 어떤 기능을 칭찬하고 어디에 불만을 갖는지**를 숫자로 본다.

### 8.1 수집 방법과 표본

| 항목 | 내용 |
|---|---|
| 기간 | 2026-08 ~ 2026-12-18 (게시물 대부분은 각 제품 출시 직후) |
| 대상 | X와 Threads의 공개 게시물. Claude Duet, OpenAI dots, Meta Muse, Gemini agent, Grok Bot, 그 밖의 업무용 AI 에이전트 |
| 방법 | 웹 검색에 노출된 게시물 본문과, X 게시물을 인용·정리한 공개 글 4곳(llms.blog의 Duet 반응 정리, note.com의 dots 실사용 X 게시물 20선, Digg의 Grok Bot 토론, Tech Twitter Pulse의 Muse 반응 집계)을 읽고 분류했다. 로그인, 게시, 댓글은 하지 않았다 |
| 제외 | 제품 회사 공식 계정과 소속 직원 게시물은 통계에서 뺐다. 광고성 목록 글과 뉴스 요약은 테마 통계에서 뺐다 |
| 분류 | 게시물 하나에 테마를 여러 개 붙였다(비율 합이 100%를 넘는다). 긍정·부정·혼합·중립 판단은 작성자가 했다 |

| 구분 | 개수 |
|---|---|
| 수집한 게시물 | 66 (X 54, Threads 12) |
| 일반 사용자 게시물 | 51 |
| 사용법 안내 글 | 10 |
| 광고·뉴스 요약 | 5 |
| **테마 통계 표본** (사용자 + 사용법 안내 중 업무 관련) | **43** |
| 제품별 (전체 66) | Duet 22, dots 21, Muse 8, Grok Bot 3, Gemini agent 1, 기타 11 |

### 8.2 전체 반응 분포

| 표본 | 긍정 | 부정 | 혼합 | 중립 |
|---|---|---|---|---|
| 일반 사용자 게시물 51개 | 30 (59%) | 12 (24%) | 4 (8%) | 5 (10%) |
| 그중 업무 관련 34개 | 22 (65%) | 5 (15%) | 3 (9%) | 4 (12%) |

부정 12개 중 7개는 업무 기능이 아니라 **비용·사용량 한도(3개)와 출시 지역·찾기 어려움(4개)** 이야기였다. 업무 기능만 보면 긍정이 크게 앞선다.

### 8.3 기능 테마별 통계 (업무 관련 43개 기준)

| 순위 | 테마 | 게시물 | 비율 | 긍정 | 부정·혼합 | 대표 반응 |
|---|---|---|---|---|---|---|
| 1 | 놓친 일·일정 충돌을 먼저 찾아 알림 | 11 | 26% | 11 | 0 | 겹친 예약과 답을 기다리는 고객 버그를 먼저 짚어 줌 (@maxifirtman, dots, note.com 정리) |
| 2 | 자리를 비워도 계속 일함 | 7 | 16% | 7 | 0 | "Close your laptop. Claude Duet keeps working" (@mark_k) |
| 3 | 아침 브리핑·정기 체크인 | 6 | 14% | 6 | 0 | "sends me one brief every morning, plus check-ins" (@nischalsharma_) |
| 3 | 한 대화창에서 여러 일 조율 | 6 | 14% | 5 | 1 | "one main conversation with my dot while it coordinates other threads" (@Angaisb_) |
| 5 | 회의 준비·회의록 | 5 | 12% | 3 | 1 | 회의 요약을 준비해 줌 (@iritec_jp) / 안건이 빠짐 (@bikbrar) |
| 5 | 메일·메신저 정리와 답장 초안 | 5 | 12% | 4 | 0 | 메일과 Slack 요청을 정리해 줌 (@danshipper) |
| 5 | 앱 연결·맥락·메모리 | 5 | 12% | 2 | 2 | "지금까지 해온 모든 일에 대한 히스토리를 알고 있으니" (@meta_pavy) / 오래된 메모리를 그대로 가져옴 (@nateherk) |
| 8 | 작업 진행 상태 보이기 | 4 | 9% | 3 | 1 | 다섯 작업 중 둘이 멈췄는데 보고가 흐릿함 (@jjpcodes) |
| 9 | 보내기·결제 전 승인 | 3 | 7% | 3 | 0 | "위험한 일은 먼저 승인을 묻는다고" (@pinesun11) |
| 9 | 예약·반복 작업 | 3 | 7% | 3 | 0 | "반복 작업은 스케줄 걸어 자동으로" (@masonjunlee, Threads) |
| 9 | 보안·권한 통제 | 3 | 7% | 1 | 0 | "에이전트 권한 승인 프로세스 설계가 새로운 핵심 역량" (@know.youngwoo, Threads) |
| 9 | 결과 품질·누락 | 3 | 7% | 0 | 3 | 직원 3분의 2는 AI로 주 0~2시간 아꼈다는 조사 공유 (@crumbler, Threads) |
| 13 | 권한 확인이 너무 많음/적음 | 2 | 5% | 1 | 1 | 안전 확인이 거의 모든 발송을 막음 (@stbenjam) / 단계별 허락 없이 더 맡기는 쪽이 좋다 (@nbaschez) |
| 14 | 시키지 않은 행동·멈추지 않음 | 1 | 2% | 0 | 1 | "when I replied to stop, it simply started the task again" (@persontradoor) |

note.com 정리분은 정리한 사람이 요약한 내용이라 원문 그대로가 아니다.

묶어서 보면 다음과 같다.

- **먼저 챙겨 주는 기능**(놓친 일 알림, 아침 브리핑, 회의 준비)을 칭찬한 게시물이 16개(37%)이고, 이 중 불만은 1개다. 6.2절의 "무엇을 물을지 몰라도 된다"가 숫자로도 확인된다.
- **자리를 비워도 일함 + 예약 작업**은 10개(23%)이고 전부 긍정이다(6.3절).
- **불만은 진행 상태·멈춤·결과 품질**에 몰려 있다(8개 중 부정·혼합 5개). 7장의 "조용히 실패할 때 등을 돌린다"와 같은 방향이다.
- **승인은 양쪽 반응이 함께 나온다.** "먼저 묻는다"는 칭찬(3개)과 "확인이 너무 많다/적다"는 상반된 반응(2개)이 같이 있다.

### 8.4 다른 집계와 비교

| 출처 | 표본 | 결과 | 비고 |
|---|---|---|---|
| Tech Twitter Pulse: Muse | X 게시물 33개, 2026-12-11~18 | 긍정 41%, 중립 56%, 부정 3% | 출시·국가 확대 소식 위주, Meta 관계자 글 포함 |
| HackerNoon "What 100 tech people think Meta's Muse is" | 반응 100개 (HN 약 41, X 약 7 등) | 긍정 23%, 부정 45%, 중립·혼합 32%. 업무·생산성 관련 17개 중 긍정 9, 부정 5 | 비율은 본문을 다시 센 대략값 |
| llms.blog Duet 출시일 반응 | X 8개 + HN 19개 | X는 승인·연동 칭찬과 사용량 한도 불만, HN은 신뢰·프라이버시 우려가 많음 | HN 토론 300점·댓글 260개 |
| note.com dots 실사용 20선 | X 게시물 약 40개 중 20개 | 긍정 15, 부정·혼합 5 | 구체적 결과가 있는 글만 고름 |

외부 집계도 같은 방향이다. **직접 써 본 사람은 먼저 챙겨 주는 기능을 칭찬하고, 지켜보는 사람은 신뢰·프라이버시·비용을 걱정한다.**

### 8.5 편향과 한계

- **표본이 작다.** 업무 관련 43개라서 테마 하나에 게시물 1~2개 차이로 순위가 바뀐다. 비율은 방향만 보여 준다.
- **영어권 얼리어답터 편향.** 개발자·창업자·인플루언서 비중이 크다. 일반 직장인의 우선순위와 다를 수 있다.
- **검색 노출 편향.** X와 Threads 페이지는 직접 열 수 없어서(robots 차단) 검색에 노출된 글과 다른 글이 인용한 글만 봤다. 많이 퍼진 글, 출시 직후 글, 긍정적인 글이 더 잡혔을 가능성이 크다.
- **Threads 한국어 게시물**은 제품 후기보다 회의록 정리 같은 일반 AI 업무 팁이 많아서 회의 준비 테마가 조금 커졌을 수 있다.
- **분류는 작성자 판단이다.**
- **읽지 못한 것:** X 트렌드 요약 페이지(Duet 초기 사용자 반응, 일본 실무 활용 반응, Muse 실사용 등), X 게시물 477개를 분석한 글(@mvanhorn "13 Muse Hacks"), Threads 검색 결과 페이지.

## 9. 왜 지금이고, 앞으로 어디로 가나 (해석)

### 9.1 왜 2026년 하반기였나 (신뢰도 중간)

- **모델**: 몇 시간짜리 다단계 작업을 끝까지 가져가는 프런티어 모델(GPT-6, Opus 5.5, Muse Spark)이 한꺼번에 나왔다.
- **실행 인프라**: 사용자별 격리 VM과 브라우저를 싸게 띄우는 기반(코딩 에이전트용으로 먼저 만들어진 클라우드 샌드박스)이 이미 있었다. dots가 Codex와, Duet이 Claude Code와, Grok Bot이 Cursor와 이어진 것이 그 흔적이다.
- **커넥터 표준화**: 수천 개 커넥터를 붙일 수 있는 플러그인·마켓플레이스 생태계가 1년 사이 커졌다.
- **결제·자격증명 인프라**: Stripe Link의 일회용 카드, 비밀번호 관리자 연동처럼 "모델이 비밀을 안 보는" 결제·로그인 수단이 생겼다.
- **수요 신호**: OpenClaw 같은 오픈소스 개인 에이전트가 메신저 + 상시 실행 구조를 먼저 보여줬다(3월 보고서). 이것이 대기업 제품의 수요 신호가 됐다는 것은 추정이다.

### 9.2 경쟁 축의 이동 (신뢰도 중간)

1. **모델 → 유통과 데이터 위치**: Meta는 WhatsApp, Google은 Gmail·안드로이드, OpenAI는 ChatGPT의 사용자 기반, Anthropic은 업무용 Claude 계정을 쥐고 있다. 10월 Jev 보고서와 같은 패턴으로, 형태는 한 달이면 복제되고 남는 것은 유통과 데이터다.
2. **얼마나 많이 하나 → 얼마나 조용히, 정확히 하나**: Duet과 Gemini가 모두 "알림을 줄이는" 방향으로 업데이트했다. 다음 경쟁은 알림 정밀도와 실패 보고 품질이다.
3. **가격**: Muse와 Gemini가 무료로 들어오면서 유료 제품은 "업무 성과"로 값을 증명해야 한다.
4. **규제**: EEA·영국·스위스가 여러 제품에서 빠져 있다. 프라이버시와 플랫폼 경쟁(WhatsApp) 이슈가 다음 변수다.

## 10. 우리 서버향 브라우저 에이전트에 주는 시사점

우리 서비스는 **사용자 PC의 Chrome에 extension을 설치하고 서버의 에이전트가 원격으로 조종하는 형태(형태 A)**다(11월 보고서 7.5장). 이번 제품군은 반대로 **클라우드 VM의 자체 브라우저가 기본**이고, 로그인·결제처럼 사람이 필요한 구간만 사용자에게 넘긴다. 두 형태는 경쟁이라기보다 보완 관계다. 아래 표의 신뢰도는 "우리 시스템에서 효과를 낼 것"이라는 판단의 확신이며, 모두 실험 전 가설이다.

| # | 가져올 것 | 근거 제품 | 우리 쪽 의미 | 비용 | 우선순위 | 신뢰도 |
|---|---|---|---|---|---|---|
| 1 | **모델 밖 권한 게이트** (행동 제안 → 정책 엔진이 허용/거부/사용자 확인, 승인은 그 요청 하나에만 유효) | Muse Sentinel, dots Custom Rules, Duet의 별도 확인 | 11월 보고서의 "정책 거부 시 우회 금지"를 구조로 강제. extension이 실행 직전 서버 정책 토큰을 검증하게 할 수 있음 | 중간 | **높음** | 높음 |
| 2 | **자격증명 비가시 원칙** (모델 입력에서 OTP·비밀번호·재설정 링크를 결정적 필터로 제거) | Muse 메일 필터, Duet 송신 분류기 | extension이 읽은 DOM·스크린샷이 서버로 갈 때 password 필드 값, OTP를 마스킹 | 낮음~중간 | **높음** | 높음 |
| 3 | **실패를 먼저 알리는 상태 모델** (진행·대기·막힘·완료, 막히면 이유와 다음 행동 보고) | Shipper의 dots 실패 사례, Duet Tasks 탭, Gemini Activity view | 장기 작업이 조용히 멈추는 것을 막음. 8월 계약의 status와 11월 `disposition`에 "사용자 통지 필요" 축 추가 | 낮음 | **높음** | 중간 |
| 4 | **하이브리드 실행 경로**: 로그인 불필요 구간은 서버 측 브라우저, 로그인된 세션이 필요한 구간만 사용자 Chrome(우리 extension) | dots의 노트북 접근 옵션, Ari의 extension+클라우드 병행 | 형태 A의 강점(사용자 로그인 세션)을 살리면서 사용자 PC 점유 시간을 줄임. 11월 보고서가 보류한 클라우드 브라우저 재평가의 근거 | 높음 | 중간 | 중간 |
| 5 | **take over 핸드오프** (로그인·결제 단계에서 사람이 잠깐 조작하고 돌려줌) | Duet 정식, Gemini, dots | extension 측에 "사용자 조작 중" 상태와 복귀 신호를 계약에 추가 | 중간 | 중간 | 중간 |
| 6 | **알림 정책 레이어** (언제 말을 걸지: 긴급도, 묶음, 조용한 시간, 주제 음소거) | Duet의 알림 감소, Gemini "가치 있을 때만" | 승인 요청이 병목이 되지 않게 묶어서 요청 | 중간 | 중간 | 중간 |
| 7 | **사람이 보는 활동 기록** (현재·과거·예약 작업, 사용한 앱 표시) | Gemini Activity view, dots Activity View, Muse 감사 기록 | 11월 보고서의 trace export와 결합 | 중간 | 중간 | 중간 |
| 8 | **결제는 일회용 카드 + 사람 승인** | Duet·Muse의 Stripe Link | 우리 범위 밖일 가능성이 높음. 결제 단계는 사용자 조작으로 넘기는 것을 기본으로 | 낮음 | 낮음 | 중간 |

가져오지 않을 것:

- **매시간 갱신하는 인물 dossier식 메모리**: 프라이버시 반발이 가장 컸다. 메모리를 쓴다면 사용자가 보고 고치고 지울 수 있는 형태로만 둔다.
- **우리가 직접 "선제적 비서" 제품을 만드는 것**: 유통(메신저·메일·OS)을 가진 회사들이 무료로 들어온 시장이다. 우리 강점은 그 제품들이 약한 **로그인된 실제 웹 업무를 안전하게 끝까지 수행하는 실행 레이어**에 있다(판단, 신뢰도 중간).

## 11. 최종 판단 및 다음 액션

Muse와 Duet으로 대표되는 개인 에이전트는 **"질문에 답하는 AI"에서 "기다리고, 일하고, 필요할 때만 묻는 AI"로의 전환**이다. 다섯 회사가 같은 스택(사용자별 클라우드 VM과 브라우저, 대규모 커넥터, 메모리, 주기 점검, 메신저형 UI, 모델 밖 권한 게이트)에 수렴했고, 차이는 유통 경로와 포지션에서 난다. 사람들이 환호하는 이유는 일이 먼저 올라오고, 앱을 닫아도 끝까지 가고, 메신저처럼 편하기 때문이다. 반대로 조용한 실패, 승인 병목, 프라이버시가 열기를 식힌다.

우리에게 이 흐름은 위협보다 기회에 가깝다. 이 제품들이 가장 어려워하는 부분이 바로 "로그인된 실제 웹사이트에서 안전하게 행동하기"이고, 그 해법(모델 밖 권한 게이트, 자격증명 비가시, 사람에게 넘기는 핸드오프, 실패 보고)은 우리 브라우저 에이전트 계약에 그대로 들어갈 수 있다.

권장 다음 액션은 다음과 같다.

1. 현재 도구 실행 경로에 **모델 밖 정책 게이트**를 둘 자리를 찾는다. 행동 분류(읽기/쓰기/보내기/결제/삭제)와 허용·승인·차단 규칙 초안을 만든다. (10장 #1)
2. extension이 서버로 보내는 관찰 데이터에서 **비밀값 마스킹 규칙**(password 필드, OTP 패턴, 재설정 링크)을 정의하고 샘플 로그로 누락률을 잰다. (10장 #2)
3. 장기 작업 상태에 "막힘(blocked)과 사유", "사용자 통지 필요"를 추가하고, 조용히 멈춘 작업 비율을 지표로 만든다. (10장 #3)
4. 11월 보고서에서 보류한 **클라우드 브라우저 형태**를 하이브리드 관점(로그인 불필요 구간만 서버)으로 다시 평가한다. (10장 #4)
5. 이 보고서는 읽기 기반이다. 한국에서 바로 쓸 수 있는 Duet과 Gemini agent를 실제로 써 보며 승인 흐름, take over, 실패 보고를 직접 기록한다.

## 검증 메모 (출처 간 불일치)

- **Duet 커넥터 수**: 미리보기 시점 자료는 6,000개 이상(DataCamp, Fullstack), 정식 출시 보도는 1만 5천 개 이상(The Decoder, 머니투데이). 시점 차이로 본다.
- **Duet 브라우저 보기·조작**: 미리보기 시점에는 불가(DataCamp), 정식 출시에서 가능(The Decoder).
- **Duet 정식 출시의 변화량**: The Decoder는 "점검 알림이 약 3분의 1 줄었다", 머니투데이는 "메일·캘린더·문서 작업의 승인 요청이 베타 대비 약 3분의 2 줄었다"고 썼다. 서로 다른 지표일 수 있어 둘 다 적었다.
- **Grok Bot 채널**: 벤더 블로그(Ariso)는 X, Slack, 음성까지 적었지만 공식 공지에서는 macOS·iOS와 봇 간 메시지만 확인했다.
- **Muse 가격**: Meta 발표는 "대부분 무료, 구독 플랜 있음"까지만 말한다. $20/$100은 경쟁사 블로그, 인도 가격(Rs 1,799/8,999)은 미확인 보도다.
- **Gemini agent 모델**: 공개 자료에서 확인하지 못했다. "Agent Compute Engine"이라는 이름은 9to5Google 기사에만 있다.
- Manus Cue, Instinct, Ari에 대한 내용은 Ari 제작사 블로그에서만 확인했다.

## 참고 자료

공식 발표

- [Introducing Muse (Meta 뉴스룸, 2026-09)](https://about.fb.com/newsroom/2026/09/introducing-muse-personal-ai-agent/)
- [Introducing dots (OpenAI, 2026-09-29, 11-03·12-14 갱신)](https://openai.com/index/introducing-dots/)
- [Introducing Grok Bot (Grok 뉴스)](https://grok.com/news/introducing-grok-bot)

출시 보도

- [MacRumors: Anthropic Launches Claude Duet, a Proactive AI Agent (2026-10-21)](https://www.macrumors.com/2026/10/21/anthropic-claude-duet/)
- [Fortune: Anthropic joins Meta and OpenAI's personal AI assistant race with Duet (2026-10-23)](https://www.fortune.com/2026/10/23/anthropic-joins-meta-and-openais-personal-ai-assistant-race-with-duet/)
- [The Decoder: Claude Duet 150개국 이상 정식 출시 (2026-12-10)](https://the-decoder.com/anthropic-officially-launches-claude-duet-in-more-than-150-countries-without-a-waitlist/)
- [머니투데이: Claude Duet 출시 (2026-12-11, 영문판)](https://www.mt.co.kr/en/tech/2026/12/11/2026121107462793221)
- [TechRadar: OpenAI launches Dots](https://techradar.com/pro/openai-launches-dots-its-always-on-ai-agents-that-are-always-watching)
- [9to5Google: Gemini app agent (2026-12-14)](https://9to5google.com/2026/12/14/gemini-app-agent)
- [Android Headlines: Gemini agent proactive assistant (2026-12)](https://www.androidheadlines.com/2026/12/google-gemini-agent-proactive-assistant-gemini-live.html)
- [MediaNama: Meta launches Muse in India as WhatsApp restricts rival AI (2026-12-16)](https://www.medianama.com/2026/12/223-meta-muse-ai-agent-india-whatsapp-competition-concerns/)

해설·비교

- [DataCamp: Claude Duet](https://www.datacamp.com/blog/claude-duet)
- [Fullstack: Dots, Duet, and the rise of AI-ssistants](https://www.fullstack.com/blog/dots-duet-and-the-rise-of-ai-ssistants)
- [The Windows Club: Is Meta Muse safe? (Sentinel 설명)](https://www.thewindowsclub.com/is-meta-muse-safe-ai-sentinel-protects)
- [Ariso: The Top 7 Proactive AI Agents in 2026 (벤더 블로그)](https://ariso.ai/blog/best-proactive-ai-agents-2026)

리뷰·사용자 반응

- [Every: Vibe Check, Duet (유료벽, 공개 부분만 확인)](https://every.to/vibe-check/vibe-check-duet-anthropic-s-always-on-agent)
- [Yahoo Finance: Meta's Muse is an impressively capable AI agent, despite some hiccups (2026-09-23)](https://finance.yahoo.com/technology/article/metas-muse-is-an-impressively-capable-ai-agent-despite-some-hiccups-173310662.html)
- [OpenAI 커뮤니티: Who's using Dots?](https://community.openai.com/t/who-s-using-dots-are-they-connecting-the-dots-for-you/1402360)
- [AgentConn: OpenAI Dots practitioners' skepticism (2026-09-30)](https://agentconn.com/blog/openai-dots-practitioners-skepticism)

프라이버시·사회적 영향

- [Malwarebytes: Meta's Muse AI files away your friendships, arguments, and secrets (2026-10-08)](https://malwarebytes.com/blog/privacy/2026/10/metas-muse-ai-files-away-your-friendships-arguments-and-secrets)
- [Futurism: People forming romantic relationships with Meta's Muse (2026-10-14)](https://futurism.com/artificial-intelligence/people-forming-romantic-relationships-meta-muse)

검색 결과로만 확인 (본문 미확인)

- [CNN: Meta says its Muse AI agent can do things for you. I put it to the test (2026-09-23, 사이트 차단으로 미열람)](https://www.cnn.com/2026/09/23/tech/meta-muse-ai-agent)
- [Axios: Meta debuts Muse Spark (2026-04-08)](https://www.axios.com/2026/04/08/meta-muse-alexandr-wang)
- [EPIC: Meta's mass data collection is not a Muse-ing](https://epic.org/metas-mass-data-collection-is-not-a-muse-ing/)

내부 문서

- [OpenClaw 보고서 요약](../march/[260303]openclaw_report/00_overview/summary.md)
- [Vercel agent-desktop 분석 및 서버향 브라우저 에이전트 적용 아이디어](../nov/agent-desktop-browser-agent-idea-report.md)
- [Jev 전략 보고서](../oct/jev-strategy-report.md)

SNS 반응 통계(8장)

- [llms.blog: Claude Duet Reactions: What People Are Saying](https://www.llms.blog/posts/what-people-are-saying-about-claude-duet-opus-5-5-wins-fans-plan-limits-the-waitlist-and-trust-draw-doubts)
- [note.com: 20 Ways to Use OpenAI dots, Based on Real Examples from X](https://note.com/takuma_hayakawa/n/n627097c87012)
- [Tech Twitter Pulse: What Tech Twitter Thinks About Muse](https://www.techtwitter.com/pulse/muse)
- [HackerNoon: What 100 Tech People Think Meta's Muse Is](https://hackernoon.com/what-100-tech-people-think-metas-muse-is)
- [Digg: Grok Bot and Instinct Draw Silicon Valley Buzz](https://digg.com/tech/t73taume)
- 개별 게시물 예: [@mark_k](https://x.com/mark_k/status/2113209130022223907), [@nischalsharma_](https://x.com/nischalsharma_/status/2127054647064162477), [@Angaisb_](https://x.com/Angaisb_/status/2104981592053616663), [@meta_pavy](https://x.com/meta_pavy/status/2131252112076242972), [@pinesun11](https://x.com/pinesun11/status/2131168507744436674), [@persontradoor](https://x.com/persontradoor/status/2122479368240824470), [@masonjunlee](https://www.threads.com/@masonjunlee/post/DaQCDpxkxdW), [@know.youngwoo](https://www.threads.com/@know.youngwoo/post/DVNUaCIj4yV), [@crumbler](https://www.threads.com/@crumbler/post/DT1bz3DiZJQ)
