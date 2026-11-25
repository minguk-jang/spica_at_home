# agent-browser와 agent-desktop: 같은 계약 철학, 다른 오류 모델링 보고서

## 1. 보고 개요

- 작성일: 2026-11-25
- 보고 목적: 한 에이전트가 두 도구(브라우저 도구, 데스크톱 도구)를 함께 가질 때, 두 도구가 어떤 계약 철학을 공유하고 오류를 어떻게 다르게 모델링하는지 정리한다. 그 차이를 우리 서비스의 도구 계약에 어떻게 녹일지 제안한다.
- 대상:
  - [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser): 브라우저 자동화 CLI (CDP 기반)
  - [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop): 데스크톱 앱 자동화 CLI (OS 접근성 트리 기반)
- 선행 문서:
  - [agent-desktop 분석 및 서버향 브라우저 에이전트 적용 아이디어](agent-desktop-browser-agent-idea-report.md): agent-desktop 단독 분석. 이 문서는 그 4.2장(오류 처분)과 5장(8월 계약 대응)을 두 도구 비교로 확장한 후속이다.
  - [브라우저 Grounding 및 Tool 실행 계약 재검토](../august/browser-grounding-tool-contract-review.md): 우리 계약의 기준 문서.
- 조사 방식: 두 저장소의 README, 공식 문서 사이트(`agent-browser.dev`)의 명령·스냅샷·보안·세션·디버깅·변경 이력 페이지를 읽었다. **실행 실험은 하지 않았다.**
- 문서 상태: 3~5장은 문서에서 확인한 사실이다. 6장은 차이의 원인에 대한 해석(추정)이다. 7~9장은 우리 서비스에 대한 제안이며 가설이다.
- 소스 코드 대조(2026-11-25): 두 저장소를 로컬에 클론해 주요 주장을 소스와 대조했다(agent-browser `f0a9835`, agent-desktop `ce2ddf0`). 결과는 문서 끝의 검증 기록에 있다. 실행은 하지 않았다.
- 코드로 확인된 agent-browser의 응답 형태: Rust CLI의 `Response` 구조체가 `success`(bool), `data`, `error`(**문자열**), `code`(선택), `warning`(선택), `recorded`(선택)를 가진다(`cli/src/connection.rs`). 즉 실패 응답은 `success:false` + `error` 문자열이 기본이고, **`code`는 일부 실패에만 붙는다**(소스 주석: "Machine-readable error code for select failures ..."). 이 때문에 아래 비교에서 agent-browser의 오류는 "대부분 코드 없는 문자열 + 일부 코드"로 읽어야 한다.
- 여전히 확인하지 못한 것:
  - agent-browser의 `/errors`, `/json-output` 페이지는 존재하지 않거나 찾지 못했다(`errors.md`는 404).
  - 위 `Response`가 CLI 쪽 역직렬화 구조체라서 데몬이 실제로 내보내는 모든 변형을 다 확인한 것은 아니다.
  - 두 도구가 공통 코드를 공유한다는 증거는 찾지 못했다.

## 2. 한 줄 결론

두 도구는 **"읽고(snapshot) → 행동하고 → 다시 읽어 검증하며, 성공 보고를 효과의 증거로 믿지 않는다"**는 철학을 공유한다. 그러나 오류를 **모델링하는 단위**가 다르다.

- agent-browser는 **명령 종류**로 재시도 안전성을 정한다. 읽기 명령은 자동 재시도하고, 상태를 바꾸는 명령은 데몬이 받은 뒤 다시 보내지 않으며, 응답이 유실되면 `outcome_unknown`을 낸다. 안전성은 응답이 아니라 **호출자가 아는 명령 분류**에 들어 있다.
- agent-desktop은 **응답 한 건마다** `disposition{delivery, retry}`를 붙인다. 같은 `click`이라도 어떤 경로(`semantic_api` / `physical_synthetic`)로 어디까지 전달됐는지에 따라 재시도 가능 여부가 달라서, 응답이 안전성을 직접 말한다.

우리 서비스는 이 둘을 **하나의 계약 위에 올려야** 한다. 에이전트가 브라우저 도구와 데스크톱 도구를 한 루프에서 오가는데, 오류를 읽는 규칙이 도구마다 다르면 에이전트가 도구별 규칙을 외워야 하고 틀리면 중복 제출이 난다. 제안은 공통 오류 코어(`code`, `disposition`, `recovery`, `details.kind`)를 두고, 도메인별 코드는 확장으로 다루는 것이다(7장).

## 3. 두 도구의 관계

### 3.1 공식 위치

| 항목 | 내용 |
|---|---|
| 역할 분담 | agent-desktop 문서가 "Desktop apps only. It does not automate web pages; use agent-browser for those."라고 명시한다 |
| 사이트 | 둘 다 `agent-browser.dev`에서 서비스한다. 데스크톱 문서는 `/desktop/*`이고 홈에 Browser/Desktop 전환이 있다 |
| 홈 문구 | "With agent-desktop, carry the work into native apps." |
| 라이선스/소속 | 둘 다 Apache-2.0, Vercel Labs |
| 저자 | 커밋 기준으로 lahfir, Railly, ctate가 두 저장소에 모두 나온다. agent-desktop은 거의 단독, agent-browser는 기여자가 많다 |
| 규모(2026-11-25) | agent-browser 스타 53.8k, 최신 v0.44.0. agent-desktop 스타 26.5k, 최신 v1.3.1 |

참고: "sibling"이나 "agent-browser for your whole computer"라는 표현은 공식 페이지에서 찾지 못했고 출시 기사와 SNS 인용에서 나온 것이다.

### 3.2 연결 방식

agent-desktop의 `launch --cdp`가 연결 고리다. 앱을 새로 띄우면서 로컬 DevTools 포트를 열고, 그 포트로 `agent-browser connect <port>`를 하면 웹 콘텐츠는 agent-browser가, 네이티브 메뉴·파일 다이얼로그·창 관리는 agent-desktop이 맡는다. 문서 인용: "agent-desktop never speaks CDP itself; it opens and verifies the port, and keeps the native UI." 코드 공유(공통 crate)의 증거는 찾지 못했다.

### 3.3 기술 차이 요약

| 구분 | agent-browser | agent-desktop |
|---|---|---|
| 제어 방식 | CDP | OS 접근성 트리 (AX / UIA / AT-SPI) |
| ref | `@e1` (맨 번호, 탭 범위) | `@<snapshot_id>:eN` (맨 번호 거부) |
| 스냅샷 | 텍스트 한 줄씩 | JSON 트리, `--skeleton`/`--root` |
| 출력 | 기본 텍스트, `--json` 선택 | 항상 JSON 봉투 한 줄 |
| MCP | `agent-browser mcp` | `agent-desktop mcp` |

## 4. 공유하는 계약 철학

두 도구가 같은 방향을 가리키는 항목이다. 우리 계약에서 도메인과 무관하게 유지할 부분이다.

| 철학 | agent-browser | agent-desktop |
|---|---|---|
| 읽기 → 행동 → 재확인 루프 | `snapshot` 후 ref로 행동, 이후 다시 읽기 | 같음 |
| 스냅샷이 바뀌면 ref가 무효 | "Replacing an element or navigating its page or iframe invalidates its refs without recycling IDs." | ref는 스냅샷 id에 묶임. 맨 번호는 `INVALID_ARGS` |
| 성공 보고를 효과의 증거로 믿지 않음 | 클릭은 대상이 숨김·비활성·뷰포트 밖·가려짐이면 "fails, instead of reporting success". 상태를 바꾸는 명령 뒤에 페이지를 다시 읽고 `warning`을 붙임 | `ok:true`는 효과 증명이 아님. 문서가 "AX return codes do not prove an effect."라고 못 박음 |
| 상태를 바꾸는 명령은 임의 재전송 금지 | 변경 명령은 데몬이 받은 뒤 다시 보내지 않음 | `retry`가 `safe`일 때만 재시도 |
| 정책으로 위험 행동을 기본 차단 | `--action-policy`, 거부는 "fail immediately", 정책 파일이 없거나 잘못되면 모든 명령 차단 | 물리 입력은 `--headed` 허가 전까지 `POLICY_DENIED`, 위험 단축키는 `--force` 없이 거부 |
| 사람 승인 단계 | `--confirm-actions` → `confirmation_required` → `confirm`/`deny`, 60초 후 자동 거부 | `POLICY_DENIED`에 "Never switch to headed mode on your own"를 붙여 에이전트의 자체 승격 금지 |
| 도구 사용 지침을 바이너리와 함께 버전 관리 | `skills get core` | `skills get desktop` |
| 부분 실패를 숨기지 않음 | batch `--bail`, 항목별 결과 | batch 비원자, 항목별 `ok` |

이 공통 목록이 "같은 계약 철학"의 실체다. 서비스 계약의 **불변 원칙**으로 삼을 수 있다.

## 5. 오류 모델링 비교 (핵심)

### 5.1 한눈에 보기

| 차원 | agent-browser | agent-desktop |
|---|---|---|
| 응답 봉투 | 문서에는 일반 봉투 규약이 없지만 코드(`Response`)로는 `{success, data?, error?: 문자열, code?, warning?}` 형태로 확인된다. 기본 출력은 텍스트다 | 항상 `{"version","ok","command","data"\|"error"}` 한 줄. 계약 버전(2.6)과 변경 이력이 공개된다 |
| 오류 코드 설계 | **명령/입력 결과 중심**의 코드(코드는 일부 실패에만 붙고 대부분의 오류는 문자열 `error`만 가진다): `not_editable`, `read_only`, `disabled`, `malformed_value`, `not_checkable`, `option_not_found`, `ambiguous`(select), `not_multiple`, `outcome_unknown`, `page_wedged`, `tab_gone` 등 (`tab_locked`는 `code` 필드가 아니라 오류 문자열의 접두어 `tab_locked: tab ... is pinned by session ...`로 확인) | **원인 범주 중심**의 코드 17개: `PERM_DENIED`, `ELEMENT_NOT_FOUND`, `APP_NOT_FOUND`, `ACTION_FAILED`, `ACTION_NOT_SUPPORTED`, `STALE_REF`, `AMBIGUOUS_TARGET`, `WINDOW_NOT_FOUND`, `TIMEOUT`, `INVALID_ARGS`, `POLICY_DENIED` 등 |
| 재시도 안전성의 위치 | **명령 분류**(코드의 `is_read_only` 허용 목록에 없는 명령은 모두 변경 명령으로 취급하는 fail-closed). "Read-only commands such as `snapshot`, `url`, and `get text` are retried automatically. A command that changes the page ... is not re-sent after the daemon receives it" | **응답마다** `disposition.retry` (`safe` / `unsafe` / `unknown`) |
| 전달 여부 | 거의 모델링하지 않음. 응답이 유실된 경우에만 `outcome_unknown` | 5단계: `not_delivered`, `delivery_uncertain`, `delivered_unverified`, `delivered_verified`, `unknown` |
| 복구 안내 | 산문: "Run `snapshot` again and use a fresh ref." 일부(`tab_gone`)만 `data.targetId`, `data.lastUrl`과 batch의 recovery 객체 | 구조화: `recovery.strategy` (`refresh_snapshot_then_retry_original` 등), `retry_after_ms`. `retry`가 `safe`일 때만 존재 |
| 원인 세분화 | `code`와 `data` 필드 | `details.kind` (`saved_ref_absent`, `saved_ref_ambiguous`, `retained_object_stale` 등) |
| 후보 제공 | `option_not_found`에 `data.options`(선택지 목록) | 로케이터 모호성, 윈도우, 앱 조회에서 `details.candidates` 최대 10개(`ref_id`, `role`, `name`, `document_order`)와 `candidate_count`(소스 확인). 저장된 ref 신원 모호성의 후보 동봉은 미확인 |
| stale ref | "Ref @eN is from a document that is no longer loaded". 같은 role과 name을 가진 유일한 요소가 있으면 대체(캡처 때 유일했던 경우에 한함) | `STALE_REF`. ref 맵의 증거로 재식별, 실패 원인을 `details.kind`로 구분 |
| 모호한 대상 | "When duplicates make the match ambiguous, the action fails without acting." 오류 문구는 문서에 없다 | `AMBIGUOUS_TARGET` + `details.kind` (`identity_not_unique` 등) |
| 타임아웃 | 기본 25초. 상태를 바꾸는 명령에서 응답이 유실되면 `outcome_unknown`으로 실패하고 재전송하지 않는다 | `TIMEOUT` 오류에 `disposition`이 붙음(예: 효과가 닿았을 수 있으면 `unknown`). 읽기 전용 관찰 후 재시도하도록 `inspect_state_then_retry_original`, `retry_after_ms` 250. 단 `recovery`는 `retry`가 `safe`일 때만 생성되므로(소스 확인) `disposition`이 `unknown`이면 붙지 않는다 |
| 사후 검증 | 성공하되 `warning`을 붙임(readback 불일치), `dialogOpened: true`, `diff snapshot`, `snapshot --delta`, `wait` | 상태를 바꾸는 동작의 readback(봉투 2.4). **사후 조건이 모순되면 `ACTION_FAILED`로 실패**할 수 있음. 오류의 `details.post_action_observation`에 읽기 전용 관찰 결과(`expected_state_observed`, `process_exited` 등) |
| 정책 거부 | 즉시 실패. 코드 없이 문자열 오류 `Action '<action>' denied by policy: <reason>`(소스 확인). 승인 필요는 `confirmation_required` 응답 | `POLICY_DENIED` + `delivery: not_delivered` + `recovery: request_explicit_policy_then_retry_original`. "모드 우회 금지" 지시 |
| 오류 판독 규칙 | 명시된 규칙을 찾지 못했다 | 문서가 "branch on `code` and `disposition`, never on `message`"라고 명시 |

### 5.2 가장 큰 차이 세 가지

**차이 1. 재시도 안전성이 어디에 사는가**

- agent-browser: 호출자가 명령 종류를 알고 있어야 한다. `snapshot`은 재시도해도 되고 `click`은 안 된다는 지식이 도구 밖(에이전트 프롬프트나 도구 정의)에 있다.
- agent-desktop: 응답이 스스로 말한다. `not_delivered/safe`면 같은 요청을 다시 보내도 중복 효과가 없다. 같은 `click` 명령이 어떤 오류에서는 `safe`, 어떤 오류에서는 `unsafe`다.
- 영향: 우리 에이전트가 두 도구를 쓸 때 브라우저 도구만 "명령 분류로 판단"하면, 서버와 extension 사이 네트워크 단절처럼 **분류로는 설명되지 않는 상황**에서 재시도 판단이 틀린다.

**차이 2. 전달 여부 모델링의 해상도**

- agent-browser는 "전달 안 됨 / 됐고 성공 / 모름(`outcome_unknown`)" 수준이다. 브라우저 쪽은 CDP가 응답을 확정적으로 돌려주는 경우가 많아서 이 정도로 충분했을 가능성이 있다(6장 해석).
- agent-desktop은 "전달 확인(`delivered_verified`)과 미확인(`delivered_unverified`)"까지 가른다. 접근성 API의 반환 코드가 효과를 보증하지 않기 때문이다.
- 영향: `delivered_verified/unsafe`("확인했고, 반복하면 두 번 적용된다")라는 개념은 브라우저 도구에도 유용하다. 클릭이 성공했고 읽어서 확인했는데 에이전트가 다시 누르는 사고를 막는다.

**차이 3. 사후 검증 실패를 어떻게 보고하는가**

- agent-browser: 명령은 **성공**으로 끝나고 `warning`이 붙는다("could not verify the result", "was changed by the page after it was entered"). 호출자가 `warning`을 읽어야 한다.
- agent-desktop: 사후 조건이 모순되면 **오류**(`ACTION_FAILED`)가 되고, 오류에 `disposition`과 읽기 전용 관찰 결과가 붙는다. `ok:true`와 효과를 분리하되, 모순을 오류로 승격한다.
- 영향: `warning`만 보는 에이전트는 경고를 놓치면 실패를 성공으로 처리한다. 우리 계약에서 "사후 검증 실패를 성공+경고로 둘지 오류로 승격할지"는 명시적으로 정해야 하는 설계 결정이다.

### 5.3 같은 이름, 다른 의미 (혼동 주의)

| 이름 | agent-browser | agent-desktop |
|---|---|---|
| `ambiguous` / `AMBIGUOUS_TARGET` | `ambiguous`는 **select 값**이 상충하는 옵션과 일치할 때 쓰는 코드다. ref 모호성은 이 코드가 아니라 "action fails without acting" | **대상 요소/윈도우**가 여러 개일 때 |
| `--cdp` | 이미 떠 있는 Chrome에 **붙는다** | 앱을 새로 띄우면서 포트를 **연다** (이미 실행 중이면 `cdp_requires_fresh_launch`) |
| 타임아웃 | 명령 대기 시간 초과. 변경 명령은 `outcome_unknown`으로 처리 | `TIMEOUT` 오류. 효과 도달 여부는 `disposition`이 말함 |

에이전트 프롬프트에 두 도구를 함께 설명할 때 이 차이가 혼동의 원인이 된다.

### 5.4 어느 쪽이 "더 낫다"가 아니다

- agent-desktop 쪽이 구조화가 더 앞서 있다(응답이 재시도 안전성을 직접 말함).
- agent-browser 쪽은 **입력 단계에서 일어나는 실패를 세분화**하는 코드가 풍부하다(`not_editable`, `read_only`, `malformed_value` 등). 에이전트가 "왜 안 됐는지"를 바로 알고 다음 행동을 고르게 하는 면에서는 이쪽이 낫다.
- 둘의 장점은 직교한다. 공통 계약은 agent-desktop의 **축**(disposition, recovery, details.kind)과 agent-browser의 **어휘**(입력 단계 실패 코드)를 합치는 것이 맞다.

## 6. 왜 다른가 (해석, 신뢰도 중간)

문서가 이유를 직접 설명하지 않는다. 아래는 문서에서 본 사실을 이은 추정이다.

1. **관찰 채널의 신뢰성 차이.** 브라우저는 CDP가 동작 결과와 오류를 비교적 확정적으로 돌려준다. OS 접근성 API는 반환 코드가 효과를 보증하지 않는다고 agent-desktop 문서가 직접 말한다. 보증이 약한 채널일수록 "전달됐는지"를 별도 축으로 모델링해야 한다.
2. **같은 명령이 여러 경로로 실행됨.** agent-desktop은 한 `click`이 `semantic_api`로도 `physical_synthetic`으로도 실행될 수 있고, 어느 경로였는지가 재전달 위험을 바꾼다. 명령 분류만으로는 안전성이 정해지지 않으니 응답마다 처분을 붙일 필요가 생겼다.
3. **프로세스 경계의 차이.** agent-browser는 CLI가 백그라운드 데몬에 보내는 구조이고, 변경 명령의 응답이 유실되는 경우(`outcome_unknown`)를 따로 처리한다. 즉 agent-browser도 "전달 모호성"을 알고 있지만 **한 코드로 요약**했다.
4. **성숙 시점과 설계 순서.** agent-desktop의 계약 버전 이력(2.1에서 `retry_command`를 지우고 `recovery`/`disposition`을 도입)은 오류 모델을 의식적으로 다듬어 온 흔적이다. agent-browser는 기능 범위가 훨씬 넓고(명령이 훨씬 많음) 오류 코드가 명령별로 늘어나는 방식으로 성장한 것으로 보인다.

이 해석은 검증하지 않았다. 중요한 점은 "원인이 무엇이든 우리는 두 방식을 모두 마주하게 된다"는 사실이다.

## 7. 우리 서비스에 녹일 방안

전제: 우리 에이전트는 서버에서 돌고, 브라우저 도구는 Chrome extension을 통해, 데스크톱 도구는 향후 Electron 앱을 통해 실행될 수 있다(아직 구축 전이라 구성안 수준이다). 두 도구를 호출하는 에이전트가 하나이므로 **오류 읽는 규칙을 하나로** 만든다.

### 7.1 공통 계약 레이어 (제안)

```json
{
  "version": "1.0",
  "ok": false,
  "tool": "browser",
  "command": "click",
  "error": {
    "code": "STALE_REF",
    "domain_code": "ref_document_unloaded",
    "message": "Ref e12 is from a document that is no longer loaded",
    "disposition": { "delivery": "not_delivered", "retry": "safe" },
    "recovery": { "strategy": "refresh_snapshot_then_retry_original" },
    "details": { "kind": "document_unloaded" }
  }
}
```

- `tool`: `browser` 또는 `desktop`. 에이전트가 어느 도구의 응답인지 알고 ref 이름공간을 섞지 않게 한다.
- `code`: **공통 어휘**. 에이전트는 이 값과 `disposition`으로만 분기한다.
- `domain_code`: 도구 고유 코드(`not_editable`, `option_not_found`, `APP_NOT_FOUND` 등)를 보존한다. 입력 단계 실패의 풍부한 정보를 잃지 않기 위함이다.
- `disposition`, `recovery`, `details.kind`는 agent-desktop의 축을 그대로 채택한다.
- 불변 원칙(4장의 철학 표)은 두 도구에 똑같이 적용한다.

### 7.2 공통 코드 매핑표 (제안, 추정 포함)

| 공통 `code` | browser 쪽 원천 | desktop 쪽 원천 | 비고 |
|---|---|---|---|
| `STALE_REF` | "Ref @eN is from a document that is no longer loaded" | `STALE_REF` | 의미가 거의 같다 |
| `AMBIGUOUS_TARGET` | "action fails without acting"(문구 없음) | `AMBIGUOUS_TARGET` | browser 쪽 오류 문구는 우리가 정의해야 한다 |
| `ELEMENT_NOT_FOUND` | `option_not_found` 등 | `ELEMENT_NOT_FOUND` | browser의 세분 코드는 `domain_code`로 보존 |
| `TARGET_GONE` | `tab_gone`, `page_wedged` | `WINDOW_NOT_FOUND`, `APP_NOT_FOUND`, `APP_UNRESPONSIVE` | 이름은 우리가 통일해야 한다 |
| `INPUT_REJECTED` | `not_editable`, `read_only`, `disabled`, `malformed_value`, `not_checkable`, `not_multiple` | `ACTION_NOT_SUPPORTED`, `ACTION_FAILED` 일부 | 에이전트에게 "대상이 이 입력을 받지 않는다"는 의미. 세부는 `domain_code` |
| `TIMEOUT` | 25초 기본, 변경 명령은 `outcome_unknown` | `TIMEOUT` | **`disposition`을 반드시 함께** 둔다 |
| `OUTCOME_UNKNOWN` | `outcome_unknown` | `TIMEOUT`이면서 `delivery: unknown` | 통합 시 `disposition.delivery = delivery_uncertain/unknown`으로 표현 |
| `POLICY_DENIED` | 정책 거부(코드 미확인) | `POLICY_DENIED` | "정책을 우회해 다른 모드/도구로 바꾸지 말 것"을 공통 규칙으로 |
| `CONFIRMATION_REQUIRED` | `confirmation_required` | 대응 없음 | 사람 승인 단계를 공통 응답 형태로 일반화 |
| `INVALID_ARGS` | 알 수 없는 플래그 거부 등 | `INVALID_ARGS` | 거의 같다 |

위 매핑은 문서의 서술을 이은 **제안**이다. 실제 응답 샘플로 검증해야 한다.

### 7.3 우리 구조에만 있는 문제: 전송 계층의 모호성

두 도구는 로컬 프로세스 안에서(CLI → 데몬/OS) 동작한다. 우리는 **서버 에이전트 → 네트워크 → extension(또는 앱)**이라는 구간이 추가된다.

- 서버가 명령을 보낸 뒤 연결이 끊기면, 명령이 클라이언트에 닿았는지 모른다. 이는 `delivery_uncertain`이다.
- agent-browser의 `outcome_unknown`(응답 유실)과 같은 종류의 문제인데, 우리 쪽에서는 **네트워크 때문에 훨씬 자주** 일어난다.
- 서버가 명령에 **멱등성 키(요청 id)**를 붙이고 클라이언트가 이미 처리한 id는 다시 실행하지 않게 하면, 재전송 여부를 분류가 아니라 프로토콜이 보증한다. 이 방안은 두 도구에 없는 설계이며 우리가 추가해야 한다(가설).
- 서버가 보낸 요청이 클라이언트에 도달했는지(`delivered`)와 효과가 확인됐는지(`verified`)를 `disposition`의 두 축으로 구분해 응답에 싣는다. 전송 계층 오류는 `not_delivered`가 아니라 `delivery_uncertain`을 기본으로 둔다.

### 7.4 에이전트 프롬프트 규칙 (한 줄 규약)

두 도구에 공통으로 넣을 지침 초안:

1. `ok`가 아니라 `code`와 `disposition`으로 분기한다. `message`는 해석하지 않는다.
2. `disposition.retry`가 `safe`일 때만 같은 요청을 다시 보낸다. `unsafe`/`unknown`이면 먼저 읽는다.
3. `POLICY_DENIED`나 `CONFIRMATION_REQUIRED`를 다른 도구나 모드로 우회하지 않는다.
4. ref는 `tool`별 이름공간이다. 브라우저 ref를 데스크톱 도구에 쓰지 않는다.
5. 사후 검증 실패는 `warning`이 아니라 오류로 취급한다(7.5의 결정에 따름).

### 7.5 결정이 필요한 설계 항목

| 항목 | 선택지 | 권장 |
|---|---|---|
| 사후 검증 불일치 | (a) 성공 + `warning` (agent-browser식) / (b) 오류 `ACTION_FAILED` (agent-desktop식) | (b). 에이전트가 경고를 놓칠 위험이 크다. 단 페이지가 값을 보정한 정상 사례(예: range의 step 보정)는 경고로 남길 여지를 둔다 |
| `code` 어휘 | 공통 어휘 단일화 / 도구별 코드 유지 | 공통 `code` + 도구별 `domain_code` 병기 |
| ref 형식 | 두 도구 통합 / 이름공간 분리 | 분리하되 `tool` 필드로 구분. agent-desktop의 `@<snapshot_id>:eN` 형식을 브라우저 쪽에도 쓸지는 별도 검토 |
| 봉투 버전 | 고정 / 계약 버전 필드 | 계약 버전 필드와 변경 이력 공개(agent-desktop 방식) |
| 사람 승인 | 도구별 / 공통 `CONFIRMATION_REQUIRED` | 공통 |

## 8. 실험 설계 제안

### 8.1 가설

- H1: 공통 `disposition`을 브라우저 도구 응답에도 붙이면 **중복 부수효과 실행**(제출, 토글, 삭제)이 줄어든다.
- H2: 전송 계층의 응답 유실을 `delivery_uncertain`으로 표시하고 멱등성 키를 쓰면, 네트워크 단절 후 **재전송으로 인한 중복 실행이 없어진다.**
- H3: 사후 검증 불일치를 경고가 아니라 오류로 승격하면 **조용한 실패(성공으로 오인)** 가 줄어든다.
- H4: 공통 코드 + `domain_code` 병기가 도구별 코드 단독보다 에이전트의 오류 복구 성공률을 높인다.

### 8.2 비교군

| 군 | 설명 |
|---|---|
| A | 현재 계약 (기준선) |
| B | A + 공통 `disposition` (브라우저 도구만) |
| C | B + 멱등성 키와 전송 계층 `delivery_uncertain` |
| D | C + 사후 검증 불일치를 오류로 승격 |
| E | D + 공통 `code` / `domain_code` 병기(데스크톱 도구가 생기면) |

### 8.3 측정 지표

- 태스크 성공률
- 부수효과 동작의 중복 실행 횟수
- 응답 유실 상황 주입(연결 강제 종료) 후 중복 실행 횟수와 복구 성공률
- 사후 검증 불일치 건수 중 에이전트가 성공으로 처리한 비율
- 오류 발생 후 복구까지의 스텝 수
- 에이전트가 `message` 문자열에 의존해 분기한 비율

### 8.4 데이터

- 기존 실행 로그에서 변경 명령의 오류·타임아웃·재시도 구간을 뽑아 **공통 코드와 `disposition`으로 오프라인 재분류**한다. 서비스 변경 없이 가능한 1차 검증이다.
- 네트워크 단절 주입 테스트는 별도 하니스가 필요하다.

## 9. 리스크와 대응

| 리스크 | 대응 |
|---|---|
| 공통 코드가 너무 추상적이어서 도구별 정보가 사라짐 | `domain_code`와 `details`를 보존한다. 공통 `code`는 에이전트의 분기용으로만 쓴다 |
| 매핑이 틀려서 `unsafe`를 `safe`로 표시 | 기본값을 `unknown`으로 두고 `not_delivered`는 전달되지 않음이 확실할 때만 부여한다 |
| 멱등성 키를 클라이언트가 지키지 않음 | 서버가 요청 id를 기록하고 중복 응답을 캐시해 같은 id에는 같은 응답을 준다 |
| agent-browser의 오류는 대부분 코드 없는 문자열이라 공통 `code`로 매핑할 때 문자열 파싱이 필요할 수 있음 | 어댑터 계층에서 안정적인 문자열 패턴(예: "no longer loaded", "denied by policy")을 공통 `code`로 변환하고, 구현 전에 실제 응답 샘플로 매핑표를 검증한다 |
| 두 도구가 빠르게 변함(agent-browser 일일 단위 릴리스) | 매핑표에 기준 버전을 기록하고 변경 이력을 추적한다 |
| 에이전트가 새 규약을 지키지 않음 | 평가에서 규약 위반(재시도 부적절, `message` 분기)을 지표로 측정한다 |
| 사람 승인 단계가 UX를 해침 | 승인 필요 행동의 범위를 정책으로 좁히고 기본값은 읽기/비파괴 행동의 자동 허용으로 둔다 |

## 10. 최종 판단 및 다음 액션

두 도구의 가치는 "도구 둘"이 아니라 **"같은 철학을 지키되 채널의 신뢰성에 맞춰 오류 모델을 다르게 한 사례 쌍"**이라는 데 있다. 우리 서비스는 이 쌍을 따라 **공통 철학은 불변 원칙으로, 오류 표현은 공통 코어 + 도메인 확장으로** 설계하는 것이 맞다. 그리고 우리에게만 있는 서버-클라이언트 전송 구간의 모호성(7.3장)은 두 도구에 없는 설계로 따로 풀어야 한다.

권장 다음 액션:

1. 기존 브라우저 도구 로그에서 변경 명령의 오류와 재시도를 샘플링해 **공통 코드 + `disposition`으로 오프라인 재분류**한다. (7.2, 8.4)
2. agent-browser를 직접 설치해 실패 응답(`--json`)의 실제 출력, 정책 거부, 모호한 ref 오류를 수집하고 7.2 매핑표를 검증한다. 응답 구조체는 소스로 확인했지만 실제 출력 샘플은 아직 없다.
3. 서버 → extension 구간의 응답 유실을 시뮬레이션해 `delivery_uncertain` 처리와 멱등성 키 설계(7.3)를 검증한다.
4. 7.5의 설계 결정(사후 검증 불일치의 처리, 공통 코드 어휘, 사람 승인)을 정하고 8월 계약 문서에 병합한다.
5. 데스크톱 도구(Electron 앱)가 생기는 시점에 7.1의 `tool` 필드와 도메인 코드를 그대로 확장한다. 그 전까지는 브라우저 도구만 이 계약으로 먼저 정리한다.

## 검증 기록 (2026-11-25, 소스 코드 대조)

두 저장소를 로컬에 클론해 소스를 읽었다. 실행은 하지 않았다. agent-desktop 쪽 대조표는 [아이디어 보고서의 검증 기록](agent-desktop-browser-agent-idea-report.md)에 있다.

**agent-browser (`f0a9835`, v0.45.0 준비 커밋, 2026-11-24)**

| 주장 | 결과 | 근거 |
|---|---|---|
| 응답이 `success`, `data`, `error`(문자열), `code`(선택), `warning`(선택) | 일치 | `cli/src/connection.rs`의 `Response` |
| `code`는 일부 실패 전용 | 일치(소스 주석) | 같은 위치 |
| 읽기 명령만 자동 재시도, 변경 명령은 전송 후 재전송 안 함 | 일치. 허용 목록(`snapshot`, `url` 등)에 없는 명령은 모두 변경 명령으로 취급 | `connection.rs`의 `is_read_only`, `send_with_retry` |
| 응답 유실 시 `outcome_unknown` | 일치 | `connection.rs` |
| 입력 단계 코드 `not_editable`, `read_only`, `disabled`, `malformed_value`, `not_checkable`, `option_not_found`, `ambiguous`, `not_multiple` | 소스에 존재 | `cli/src/native/*` |
| `page_wedged`, `tab_gone`, `no_har_recording`, `baseline_mismatch`, `no_baseline`, `confirmation_required` | 소스에 존재 | 같음 |
| `tab_locked` | **코드 필드가 아니라 오류 문자열 접두어** | `native/actions.rs` |
| 기본 타임아웃 25,000ms | 일치(도움말 텍스트) | `output.rs`, `flags.rs` |
| 정책 거부 형태 | 코드 없는 문자열 `Action '<action>' denied by policy: <reason>`. 정책 파일 로드 실패 시 `action policy failed to load: ...` | `native/policy.rs`, `native/actions.rs` |
| 오래된 ref 오류 "is from a document that is no longer loaded" | 일치 | `native/element.rs` |
| 데몬 구현 언어 | **Rust**(`cli/src/native/daemon.rs`). Node/pnpm은 대시보드 빌드에 필요(README) | `cli/src/native/`, README |

**수정한 항목**: 실패 응답 형태를 "확인 불가"에서 "구조체로 확인"으로, 정책 거부 오류를 "문구 없음"에서 실제 문자열로, `tab_locked`를 코드가 아닌 문자열 접두어로 고쳤다. 그리고 앞서 구두로 언급했던 "agent-browser 데몬은 Node/TS 일부 포함"은 틀렸다. 데몬은 Rust 네이티브다.

**문서 기준으로만 확인된 항목(코드 미확인)**: 확인 대기열의 60초 자동 거부(소스에서 해당 상수를 찾지 못했다), `diff`/`snapshot --delta` 출력 형식, MCP 종료 코드, 스타/이슈 수.

**agent-desktop 쪽 보완 확인**: 요소 모호성에도 후보 10개가 붙는다(`cardinality.rs`), `recovery`는 `retry`가 `safe`일 때만 생성된다(`output.rs`), 기본 처분값은 `Unknown`이다.

## 참고 자료

공식:

- [agent-browser GitHub](https://github.com/vercel-labs/agent-browser)
- [agent-desktop GitHub](https://github.com/vercel-labs/agent-desktop)
- [agent-browser 문서 사이트](https://agent-browser.dev)
- [agent-browser snapshots](https://agent-browser.dev/snapshots.md)
- [agent-browser commands](https://agent-browser.dev/commands.md)
- [agent-browser security](https://agent-browser.dev/security.md)
- [agent-browser sessions](https://agent-browser.dev/sessions.md)
- [agent-browser debugging](https://agent-browser.dev/debugging.md)
- [agent-browser diffing](https://agent-browser.dev/diffing.md)
- [agent-browser changelog](https://agent-browser.dev/changelog.md)
- [agent-desktop 문서](https://agent-browser.dev/desktop)
- [agent-desktop errors and recovery](https://agent-browser.dev/desktop/errors-and-recovery)
- [agent-desktop json-output](https://agent-browser.dev/desktop/json-output)
- [agent-desktop Chromium and Electron 가이드](https://agent-browser.dev/desktop/guides/chromium-and-electron)

해설과 기사 (2차 자료):

- [AgentConn](https://agentconn.com/blog/vercel-agent-desktop-computer-use-land-grab/)
- [MarkTechPost](https://www.marktechpost.com/2026/10/31/vercel-labs-agent-desktop-computer-use/)

내부 문서:

- [agent-desktop 분석 및 서버향 브라우저 에이전트 적용 아이디어](agent-desktop-browser-agent-idea-report.md)
- [브라우저 Grounding 및 Tool 실행 계약 재검토](../august/browser-grounding-tool-contract-review.md)
- [agent-browser 보고서 요약](../march/[260303]agent-browser_report/00_overview/summary.md)
