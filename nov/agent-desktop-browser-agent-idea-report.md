# Vercel agent-desktop 분석 및 서버향 브라우저 에이전트 적용 아이디어 보고서

## 1. 보고 개요

- 작성일: 2026-11-25
- 보고 목적: Vercel Labs의 `agent-desktop`이 접근성 트리 기반 computer use를 어떻게 설계했는지 정리하고, 우리가 서비스 중인 서버향 브라우저 에이전트에 가져올 만한 기능을 골라 우선순위를 매긴다.
- 대상: [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) (Apache-2.0, Rust CLI + C 라이브러리)
- 선행 문서:
  - [브라우저 Grounding 및 Tool 실행 계약 재검토](../august/browser-grounding-tool-contract-review.md): 이 보고서의 비교 기준이다. 8월 문서가 제안한 계약 항목을 agent-desktop이 어떻게 구현했는지 대조한다.
  - [agent-browser 보고서](../march/[260303]agent-browser_report/00_overview/summary.md): agent-desktop의 형제 프로젝트다. `@ref`, 스냅샷, 데몬 구조의 출발점이다.
  - [DeepSeek Engram 아이디어 보고서](../sep/deepseek-engram-browser-agent-idea-report.md): 접근성 트리 정규화와 화면 해시 키 아이디어와 연결된다.
- 후속 문서: [agent-browser와 agent-desktop: 같은 계약 철학, 다른 오류 모델링](agent-browser-desktop-error-model-report.md). 두 도구의 오류 모델 차이와 우리 서비스의 공통 계약 제안은 그 문서에서 다룬다. 이 문서의 4.2장과 5장을 확장한 것이다.
- 조사 방식: GitHub 저장소(README, 이슈 목록), 공식 문서 사이트(`agent-browser.dev/desktop`, 13개 페이지), 출시 기사와 해설 글을 읽었다. **설치나 실행 실험은 하지 않았다.**
- 문서 상태: 3~6장은 문서에서 확인한 사실이다. 7~9장은 우리 시스템에 대한 판단과 가설이며 신뢰도를 함께 표기한다. 우리 서비스의 실제 코드는 이번에 열어보지 않았고(이 repo에는 프로덕션 서비스 코드가 없다), 8월 문서가 기술한 계약 구조를 기준으로 갭을 추정했다. 서비스 배포 형태는 대화로 확인했다: **사용자 PC의 Chrome에 extension을 설치하고, 서버의 에이전트가 이를 원격으로 조종하는 형태(형태 A)**다. 이 전제가 서버향 데스크톱 제어 적용 범위를 크게 좁히므로 7.5장에서 따로 다뤘다. 7.5장의 Chrome 관련 사실은 웹 검색 요약에서 가져온 것이다. `--load-extension` 제거(Chrome 137, 브랜드 빌드 한정)는 Chromium extensions 메일링리스트 PSA(2025-04)로 확인했지만, 현재 상태는 도입 전에 릴리스 노트로 재확인해야 한다. `chrome.debugger`로 파일 선택 인터셉트가 되는지는 여전히 미확인이다. 문서 끝에 검증 기록(코드 대조 결과)을 별도로 두었다.

## 2. 한 줄 결론

agent-desktop은 데스크톱을 다루는 도구지만, 가치의 대부분은 **"에이전트가 호출하는 도구의 실행 계약을 어떻게 설계하는가"**에 있다. 스냅샷 id가 박힌 ref, 실행 전 신원 재검증, `delivery × retry`로 분리한 오류 처분(disposition), 읽기 전용 사후 관찰, 세션 단위 격리와 trace가 그것이다. 이 항목들은 8월 보고서가 "먼저 구조화하자"고 제안한 목록과 거의 겹친다.

따라서 우리가 가져올 것은 두 갈래다.

1. **계약과 운영 패턴**: `disposition`, 세션 네임스페이스, trace export, 예산 기반 부분 스냅샷. 서버향 서비스에 바로 효용이 있고 비용이 낮다.
2. **서버향 데스크톱 제어 자체**: 데스크톱 제어는 서버에서도 가능하다. Xvfb + D-Bus + AT-SPI + 창 관리자를 넣은 컨테이너나 microVM을 테넌트별로 띄우고 `exec`로 명령을 흘리는 패턴이 공식 문서에 있다(7.4장). 브라우저 에이전트가 CDP로 닿지 못하는 영역(네이티브 파일 다이얼로그, OS 권한 팝업, 다운로드/인쇄 창, 브라우저 밖 앱)을 메우는 후보다. 다만 원격 운영은 아직 "수동 설정"이고 한도·비용·동시성 문서가 없어서 **작은 PoC로 검증할 단계**다.
   - **단, 우리 서비스는 사용자 PC의 Chrome에서 도는 extension이라 이 컨테이너 패턴을 직접 적용할 수 없다(7.5장).** extension은 브라우저 샌드박스 안에서 돌아 OS 접근성 API를 쓸 수 없고, agent-desktop을 쓰려면 사용자 PC에 네이티브 호스트를 설치시켜야 해서 비용과 위험이 크다. 이 패턴은 훗날 클라우드 브라우저 형태를 도입할 때를 위한 참고로 남긴다. 현재는 CDP(`chrome.debugger`)로 네이티브 다이얼로그를 우회하는 쪽이 우선이다.

접근성 API 기반 읽기와 headed 입력은 웹 페이지 안에서는 DOM/Playwright보다 이점이 약하다. 가치는 "브라우저 바깥"에서 나온다.

## 3. agent-desktop이란

### 3.1 한 줄 정의

OS의 접근성 트리를 JSON으로 읽고, 요소마다 ref를 발급하고, ref로 동작을 실행하는 CLI. 저장소 소개문은 "Computer use CLI for AI agents"다. README는 "agent-desktop has no model inside"라고 못 박는다. 관찰·행동·검증 루프는 전부 에이전트 쪽에 있고, 이 도구는 부품이다.

### 3.2 구성

| 항목 | 내용 |
|---|---|
| 언어/구조 | Rust. `agent-desktop-core`가 `PlatformAdapter` trait 하나로 OS에 접근하고, 플랫폼 crate는 컴파일 타임에 하나만 선택된다 |
| 플랫폼 | macOS 13+ (AX API), Windows 10 1809+ (UI Automation), Ubuntu 24.04+ (AT-SPI) |
| 인터페이스 | CLI, C 라이브러리(`libagent_desktop_ffi`), MCP(`agent-desktop mcp`, 툴 이름 `desktop_<command>`) |
| 명령 | 61개 이름, 57개 동작. `key-down/up`, `mouse-down/up`은 "데몬이 키를 해제할 수 있을 때까지" 실행을 거부한다 |
| 범위 밖 | CONTRIBUTING이 내장 LLM, GUI/TUI, 브라우저 자동화, 매크로 녹화를 명시적으로 제외한다 |
| 지표(2026-11-25) | 스타 26.5k, 포크 2.0k, 커밋 355, 열린 이슈 98 |

### 3.3 기본 루프

```text
snapshot --app Finder -i      → JSON 트리 + @s8f3k2p9:e8 같은 ref
click @s8f3k2p9:e8            → 접근성 API로 동작 (headless 기본)
snapshot                      → 다시 읽어서 효과 확인
```

`ok: true`는 "명령이 전달됐거나 이미 만족된 상태"일 뿐 효과의 증거가 아니다. 문서가 여러 번 강조하는 원칙이다: "AX return codes do not prove an effect."

## 4. 핵심 설계 패턴

### 4.1 Ref는 스냅샷에 묶인 증거 기반 식별자

- 형식: `@<snapshot_id>:eN`. 앞부분은 세션이 아니라 **스냅샷 id**다. 맨 `@e8`은 `INVALID_ARGS`로 거부한다.
- `eN`은 스냅샷마다 깊이 우선으로 매긴다. 이후 drill-down 스냅샷은 카운터를 이어서 쓴다.
- ref 맵에는 라이브 핸들이 아니라 **증거**(pid, process_instance, role, name, value, native_id, 캡처 시점 유일성, 경로)를 저장한다. 사용할 때마다 증거로 요소를 다시 찾는다.
- 해석 순서와 오류가 분리되어 있다.

| 상황 | 오류 | details.kind |
|---|---|---|
| ref 형식 불량 | `INVALID_ARGS` | - |
| 스냅샷 없음 | `SNAPSHOT_NOT_FOUND` | - |
| ref 키 없음 | `STALE_REF` | - |
| 저장된 요소 주소 불일치(macOS) | `STALE_REF` | `retained_object_stale` |
| 캡처 때 이미 유일하지 않았음 | `AMBIGUOUS_TARGET` | `identity_not_unique` |
| 지금 일치 0개 | `STALE_REF` | `saved_ref_absent` |
| 지금 일치 2개 이상 | `AMBIGUOUS_TARGET` | `saved_ref_ambiguous` |
| 판단 불가 | `TIMEOUT` | `resolution_identity_unknown` |

- 크기 제한: ref 맵 1MB, 네임스페이스당 스냅샷 128개(초과 시 96개까지 정리).
- 시간 기반 TTL은 없다. 문서는 "오래된 ref가 계속 해석되더라도 의존하지 말라"고 경고한다.

### 4.2 오류 처분(disposition): 전달 여부와 재시도 가능성을 분리

모든 오류에 `disposition = {delivery, retry}`가 붙는다. 에이전트는 `message`가 아니라 `code`와 `disposition`으로 분기하라고 문서가 지시한다.

| delivery | retry | 의미 |
|---|---|---|
| `not_delivered` | `safe` | 입력이 앱에 닿지 않았다. 반복해도 중복 효과 없음 |
| `delivery_uncertain` | `unsafe` | 입력이 도달했을 수 있음 |
| `delivered_unverified` | `unsafe` | 전달했으나 효과 미확인 |
| `delivered_verified` | `unsafe` | 전달 후 읽어서 확인함. 반복하면 두 번 적용됨 |
| `unknown` | `unknown` | 확정된 것이 없음 (예: 부수효과가 있었을 수 있는 TIMEOUT) |

- `retry`가 `safe`일 때만 `recovery`가 붙는다: `refresh_snapshot_then_retry_original`, `inspect_state_then_retry_original`(+`retry_after_ms`), `request_explicit_policy_then_retry_original`.
- 인용: "A repeated `click` can submit twice, and a repeated `toggle` undoes itself."
- `POLICY_DENIED`에는 "Never switch to headed mode on your own to get past the error."라는 지시가 붙는다. 정책 거부를 에이전트가 우회하지 못하게 하는 장치다.

### 4.3 사후 관찰은 읽기 전용

`error.details.post_action_observation`은 동작 후 상태를 **읽기만** 하고 동작을 반복하지 않는다. outcome은 `expected_state_observed`, `process_exited`, `process_crashed`, `owner_unavailable`, `observation_failed`, `timed_out`, `identity_unavailable`로 나뉜다. 그래도 `expected_state_observed`가 "그 동작이 상태를 만들었다"는 증명은 아니라고 문서가 선을 긋는다.

### 4.4 세션 네임스페이스, trace, 멀티 에이전트

- 세션은 `sessions/<id>/` 디렉터리다. `session.json`, 스냅샷 네임스페이스, `trace/`로 구성된다. id는 `run-<unix-ms>-<pid>-<counter>`.
- 한정된 ref는 그 세션에서만 유효하다. 다른 세션이나 세션 없음으로 쓰면 `SNAPSHOT_NOT_FOUND`다.
- 선택 순서: `--session` 플래그 → `AGENT_DESKTOP_SESSION` → 전역 네임스페이스.
- `session end`는 세션을 봉인한다. 이후 명령은 `session_ended`로 실패한다.
- 멀티 에이전트: `--agent-id`로 하위 에이전트를 구분한다. 스냅샷은 세션 단위로 공유하고 cursor는 에이전트마다 따로 둔다. 동작은 상호 배제 락(interaction lease)으로 차례를 지킨다. 락의 구현 세부는 문서에서 확인하지 못했다.
- trace: `trace show`, `trace export`(자체 완결형 HTML 뷰어). 새 세션은 기본으로 trace를 켠다. `--screenshots`는 동작 전후 스크린샷과 ref 맵 사본을 저장하는데, **비식별화가 없다.**

### 4.5 batch: 제한된 순차 실행, 원자성 없음

- 최대 64개 항목, 입력 1MiB, 출력 4MiB, 기본 타임아웃 60초.
- **실행 전 전체 검증**을 하고, 하나라도 잘못되면 아무것도 실행하지 않는다.
- 실행은 비원자적이다. 앞 항목은 되돌리지 않고, 재시도도 하지 않는다. `semantics: {atomic: false, batch_retries: false}`를 응답에 명시한다.
- 같은 batch 안에서 만든 snapshot의 ref는 이름을 알 수 없으므로 쓰지 못한다. 스냅샷은 별도 호출로 한다.
- batch 전체가 실패해도 `ok: true`, exit 0이다. 항목별 `ok`를 읽어야 한다.

### 4.6 스냅샷 예산과 부분 결과

- `--interactive-only`, `--compact`, `--max-depth`(기본 10은 코드로 확인, 최대 50은 문서 기준)로 줄인다.
- `--skeleton`으로 먼저 큰 구조만 보고, `--root @...:eN`으로 한 영역만 drill-down한다.
- `find`(`--first/--nth/--count/--limit`), `get`, `is`는 필요한 것 하나만 읽는다.
- 예산을 다 쓰면 실패하지 않고 `ok: true` + `complete: false` + `truncated: true`로 돌려준다. 잘린 노드에는 `subtree_truncated: true`가 붙는다.
- 빈 필드와 빈 배열은 아예 생략한다. 모르는 키는 무시하라고 문서가 말한다.

### 4.7 계약 버전과 내장 스킬

- 응답마다 `"version": "2.6"`을 싣는다. 변경 이력이 공개되어 있다. 2.1에서 `retry_command`를 지우고 `recovery`/`disposition`을 넣었고, 2.2에서 예산 초과를 `complete:false`로 바꿨고, 2.4에서 상태 변경 동작에 readback을 넣었고, 2.6에서 신원 검증을 강화했다.
- `agent-desktop skills get desktop|platform|macos`로 **바이너리에 내장된, 해당 버전에 맞는 사용 지침**을 꺼낸다. CONTRIBUTING은 "명령이나 플래그를 바꾸면 해당 스킬도 갱신하라"고 규칙화했다.

### 4.8 격리와 권한

- sandbox는 데스크톱만 분리하고 "네트워크나 호스트는 분리하지 않는다". 게스트는 자체 상태 루트를 쓴다.
- 접근성 권한은 셸이 아니라 agent-desktop을 실행한 앱(터미널, IDE)에 부여된다.
- 비밀값은 `--stdin`으로 넘기고 batch에 넣지 말라고 한다. batch JSON이 프로세스 인자에 노출되기 때문이다.
- 위험한 단축키(`cmd+q` 등)는 `--force` 없이는 `POLICY_DENIED`다.

## 5. 8월 계약 보고서와의 대응

8월 보고서가 제안한 항목을 agent-desktop이 어떻게 처리했는지 대조한다. "어느 쪽이 맞다"가 아니라 우리 계약을 보강할 단서를 찾는 표다.

| 8월 제안 항목 | agent-desktop 구현 | 우리에게 주는 시사점 |
|---|---|---|
| snapshot 식별자 | ref 안에 `snapshot_id` 내장 (`@s8f3k2p9:e8`) | 요청에 별도 필드를 두는 대신 ref에 묶는 방식도 가능. 단 파싱 책임이 생긴다 |
| DOM/state revision | 명시적 revision 없음. 증거 기반 재식별로 대체 | 우리는 revision이 있으니 유지하고, 증거 재식별을 보조로 얹을 수 있다 |
| client-owned opaque ref | ref 맵은 서버(상태 루트) 소유, 증거 저장 | 서버향이면 ref 맵을 세션 저장소에 두는 설계가 자연스럽다 |
| 실행 전 expected identity 검증 | 사용 시마다 증거로 재식별, 불일치 시 `STALE_REF`/`AMBIGUOUS_TARGET` | 8월의 `expected{role,name,identity_hash}`와 같은 방향. 오류를 `details.kind`로 세분화한 점이 참고가 된다 |
| 실행 여부와 목표 달성 여부 분리 | `ok:true` ≠ 효과 증명. `delivered_unverified`와 `delivered_verified`를 구분 | 8월의 status 분리를 `delivery` 축으로 한 번 더 정리할 수 있다 |
| postcondition 검증 | 사후 관찰은 읽기 전용, 동작 반복 금지 | 우리 postcondition 평가가 재실행을 유발하지 않도록 원칙을 못 박을 수 있다 |
| 구조화된 status와 retry policy | `code` + `disposition` + `recovery`, `message`로 분기 금지 | 8월의 `ambiguous`, `stale_ref`, `no_effect`에 **재시도 안전성 축**을 추가하자는 제안이 된다 |
| timeout 이후 부수효과 불명확 시 자동 재실행 금지 | `unknown/unknown` 처분 | 8월에서 "보류"한 항목에 명확한 분류 기준이 생긴다 |
| telemetry | trace + 세션 + HTML export | 우리 telemetry 위에 사람이 볼 수 있는 재생 뷰를 얹는 아이디어 |

차이도 분명하다.

- **관찰 소스**: agent-desktop은 OS 접근성 트리뿐이라 요소 신원이 약하다(native_id가 없는 앱이 많다). 우리는 DOM과 CDP를 쓸 수 있어 신원 신호가 훨씬 풍부하다. 그래서 증거 기반 재식별은 우리에게 더 강하게 적용할 수 있다.
- **실행 위치**: agent-desktop은 사용자 PC에서 로컬 프로세스로 돈다. 우리는 서버향이라 다중 테넌트, 장기 실행, 원격 세션이 기본 전제다. 세션·격리 설계는 우리 쪽이 더 무겁다.

## 6. agent-desktop의 약점과 한계

채택 판단에서 감안한다.

- **접근성 트리가 없으면 보이지 않는다.** 게임, 커스텀 렌더링 앱, 일부 레거시 앱은 대상이 아니다. 기사들도 반복해서 지적한다.
- **웹은 대상이 아니다.** 저장소가 브라우저 자동화를 범위 밖으로 둔다. 웹은 형제 프로젝트 agent-browser가 맡는다.
- **성능을 입증한 벤치마크가 없다.** 토큰 효율과 정확도 우위는 설계 논리와 소개 글에 의존한다. 독립 벤치마크는 찾지 못했다.
- **플랫폼 성숙도가 고르지 않다.** 열린 이슈 98건 중 보이는 상위 15건에서 Windows 버그가 많다(#677 모든 snapshot 실패, #700 `lease_directory_untrusted`, #721 Electron snapshot 타임아웃). macOS는 윈도우 판별 불일치(#735), launch 인자 무시(#709), Electron 메뉴바 무반응(#674) 등이 있다.
- **일부 문서가 불일치한다.** 오류 코드 수가 "16개"로 적혀 있지만 표에는 17개가 있다(소스의 `ErrorCode` enum도 17개로 확인했다)(이슈 #649에도 같은 주제가 올라와 있다). 락/데몬 설계는 읽은 페이지에 없다.
- **속도가 빠르다.** 기사들은 계약 버전 1.0/1.1을 말하는데 현재 응답 버전은 2.6이다. 기사의 숫자는 시점이 섞여 있어 저장소를 직접 확인하는 편이 안전하다.
- 기사의 스타 수(2.2k, 6.9k, 13k)와 출시일(10/27~31)이 제각각이라 2차 자료의 수치는 신뢰하지 않았다.

## 7. 서버향 브라우저 에이전트에 가져올 기능

### 7.1 채택 후보 매트릭스

신뢰도는 "우리 시스템에서 이 항목이 효과를 낼 것이라는" 판단의 확신이다. 아직 실험하지 않았으므로 모두 가설이다.

| # | 기능 | 우리 쪽 갭 | 기대 효과 | 구현 비용 | 우선순위 | 신뢰도 |
|---|---|---|---|---|---|---|
| 1 | **오류 처분 `disposition {delivery, retry}`** | 8월 문서가 지적한 timeout 후 부수효과 불명확 문제, 자연어 오류 오해 | 중복 제출, 이중 토글 방지. 재시도 정책을 에이전트가 아니라 계약이 소유 | 낮음 (스키마와 분류 표) | **높음** | 높음 |
| 2 | **오류 `code` + `details.kind` 세분화와 `candidates` 동봉** | `ambiguous`, `stale_ref` 구분이 거칠 수 있음 | 에이전트가 후보 중에서 고르는 복구가 가능. agent-desktop은 로케이터가 여러 요소와 일치할 때 `AMBIGUOUS_TARGET`에 후보를 최대 10개(`ref_id`, `role`, `name`, `document_order`)와 `candidate_count`를 싣는다(소스 `cardinality.rs`에서 확인). 윈도우와 앱 조회에도 후보 10개 제한이 있다. 저장된 ref의 신원이 모호한 경우(`saved_ref_ambiguous`)의 후보 동봉은 미확인 | 낮음~중간 | **높음** | 높음 |
| 3 | **읽기 전용 사후 관찰 원칙** | 8월 postcondition은 있으나 "재실행 금지" 원칙이 계약에 없을 수 있음 | 검증 단계가 부수효과를 만들지 않음 | 낮음 (원칙+필드) | **높음** | 중간 |
| 4 | **세션 네임스페이스와 봉인(seal)** | 서버향이면 다중 사용자·다중 태스크가 기본. ref와 스냅샷이 섞이면 위험 | 크로스 세션 ref 오용 차단, 종료된 세션 재사용 차단 | 중간 | **높음** | 중간 |
| 5 | **스냅샷 예산 + 부분 결과 (`complete:false`)** | 큰 페이지에서 snapshot 실패 또는 과대 토큰 | 실패 대신 "여기까지 읽었다"로 계속 진행 가능 | 중간 | 중간 | 중간 |
| 6 | **skeleton → `--root` drill-down, `find/get/is`** | 전체 트리를 매번 프롬프트에 싣는 비용 | 토큰 절감. 8월 문서가 "보류"한 snapshot 개선의 구체적 설계안이 된다 | 중간~높음 | 중간 | 중간 |
| 7 | **trace export (자체 완결형 HTML)와 동작 전후 스냅샷** | 실패 분석이 로그 텍스트 중심일 가능성 | 사람이 재생해서 보는 디버깅, 고객 지원용 증거 | 중간 | 중간 | 중간 |
| 8 | **batch의 의미론 명시** (비원자, 재시도 없음, 사전 전체 검증) | 다단계 동작을 묶을 때 부분 실패 처리 | 부분 실패를 에이전트가 오해하지 않음 | 낮음 | 중간 | 중간 |
| 9 | **계약 버전 필드와 변경 이력** | 에이전트 프롬프트와 도구 스키마가 따로 바뀔 때 어긋남 | 클라이언트·서버 버전 불일치 탐지 | 낮음 | 중간 | 중간 |
| 10 | **정책 거부 시 모드 우회 금지 문구** | 권한 모드(read-only/guard/full)가 있는 서비스라면 에이전트의 자체 승격 위험 | 승인 절차를 에이전트가 건너뛰지 못하게 함 | 낮음 | 중간 | 중간 |
| 11 | **도구 사용 지침을 도구와 함께 버전 관리** (`skills get`) | 프롬프트 지침과 도구 계약의 드리프트 | 지침과 계약을 같은 릴리스로 묶음 | 중간 | 낮음 | 낮음 |
| 12 | **빈 필드 생략 규칙** | 응답 JSON 크기 | 토큰 소폭 절감 | 낮음 | 낮음 | 중간 |

### 7.2 웹 페이지 안에서는 이점이 약한 것 / 조건부로 보는 것

초판에서는 이 표를 "가져오지 않을 것"으로 두었으나, 서버향 데스크톱 제어가 가능하다는 점(7.4장)을 반영해 "조건부"로 고쳤다.

| 기능 | 판단 |
|---|---|
| OS 접근성 API 기반 읽기/실행 | **웹 페이지 안**에서는 DOM/CDP가 신원 신호가 더 풍부해 이점이 약하다. **브라우저 바깥**(네이티브 다이얼로그, OS 팝업, 다른 앱)에서는 유일한 선택지일 수 있다 |
| headless/`--headed` 입력 모델 | 기본 headless(접근성 API) + 물리 입력은 명시적 허가라는 **정책 모델**이 참고된다. `--headed`는 "물리 입력 사용 허가"이지 강제가 아니며, 결과에 `data.steps`로 실제 경로(`semantic_api`/`physical_synthetic`)를 남긴다 |
| cursor overlay | 표현용이다. 서버에서 사람에게 실시간 화면을 보여줄 때만 의미가 있고 Linux는 X11 한정이다 |
| sandbox | 로컬 macOS VM 공급자는 서버용이 아니다. 서버향은 Vercel Sandbox(호스티드 Linux microVM)나 Docker 패턴이 해당한다(7.4장) |
| `key-down`/`mouse-down` 거부 | 해제 보장이 없으면 거부하는 원칙(fail-closed)을 참고한다 |

### 7.3 구체적 스키마 스케치 (가설)

8월 문서의 요청 계약에 이어 응답 쪽을 이렇게 보강하는 안이다. 확정이 아니라 논의용 초안이다.

```json
{
  "version": "1.1",
  "ok": false,
  "command": "click",
  "error": {
    "code": "AMBIGUOUS_TARGET",
    "message": "2 elements match",
    "disposition": { "delivery": "not_delivered", "retry": "safe" },
    "details": {
      "kind": "saved_ref_ambiguous",
      "candidates": [
        { "ref": "@s8f3k2p9:e12", "role": "button", "name": "test", "scope": "section_test_cases" },
        { "ref": "@s8f3k2p9:e47", "role": "button", "name": "test", "scope": "section_history" }
      ]
    }
  }
}
```

- `not_delivered`일 때만 에이전트가 같은 요청을 다시 보내도 된다. 그 외에는 먼저 상태를 읽는다.
- 8월 문서의 `status`(`ambiguous`, `stale_ref`, `no_effect`)는 `code`에 대응시키고 `disposition`을 직교 축으로 추가한다.

### 7.4 서버향 데스크톱 제어: 문서에 있는 패턴

서버에서 데스크톱을 제어하려면 "로그인된 사용자의 그래픽 세션"을 서버 안에 직접 만들어야 한다. agent-desktop 문서에서 확인한 구성은 다음과 같다.

**필수 조건 (Linux 페이지)**

- 사용자의 그래픽 세션, 실행 중인 AT-SPI 버스, 창 관리자가 필요하다.
- "A TTY login, an SSH shell without those variables, a container without a bus, or another user's session sees no apps." 즉 그냥 SSH로 들어가서는 아무 앱도 안 보인다.
- 검증된 구성은 Xvfb + openbox(GNOME Shell 없음)이고, GNOME이 "측정된 데스크톱"이다.
- Ubuntu 24.04+ (glibc 2.35 이상), x86_64/aarch64.
- Qt 앱은 `QT_ACCESSIBILITY=1`, Chromium은 `--force-renderer-accessibility`가 필요하다. Electron은 플래그가 필요 없으나 setuid `chrome-sandbox`가 없으면 `--no-sandbox`가 필요하다.
- 창 관리자가 없으면 `ACTION_NOT_SUPPORTED`로 실패한다.

**패턴 A: Docker 컨테이너 (공식 가이드)**

- `debian:bookworm-slim` + `xvfb openbox dbus x11-utils at-spi2-core libatk-bridge2.0-0`, 비루트 사용자 `agent`, `CMD ["sleep","infinity"]`.
- `agent-desktop-run` 래퍼가 `:99`(1280x800)에 Xvfb, openbox, 세션 D-Bus를 필요할 때 띄우고 주소를 `~/.agent-desktop-session/env`에 기록한 뒤 `exec agent-desktop "$@"`를 한다.
- 호스트에서 `docker exec <container> agent-desktop-run snapshot --app mousepad -i`처럼 호출한다.
- 문서의 한계 서술: 화면이 없는 headless이고, 바이너리 아키텍처가 컨테이너와 맞아야 하며, `sandbox` 명령은 컨테이너 안에서 쓰지 못한다. **"Running the container on a remote host is a manual setup today. A remote option is coming."**

**패턴 B: Vercel Sandbox (호스티드 Linux microVM)**

- `ad-desktop` 이미지를 한 번 만들어 둔다(Xvfb, D-Bus, AT-SPI, 앱, agent-desktop 바이너리, `agent-desktop-run`).
- `Sandbox.create({ name, image })`로 만들고(기본 영속), `sandbox.runCommand({ cmd: "agent-desktop-run", args })`로 명령을 실행한다. `Sandbox.get({ name })`으로 이어서 쓴다. 명령마다 JSON 봉투 하나가 나온다.
- 새로 만들거나 재개한 샌드박스는 첫 명령에서 세션을 띄우느라 약 1초가 더 든다. 이후 명령은 세션을 재사용한다.
- 호스트와 게스트의 통로는 SDK의 `runCommand`뿐이다(MCP, 포트, SSH는 문서에 없음).
- 인증은 `VERCEL_OIDC_TOKEN`이며, Vercel 위에서 돌면 런타임이 토큰을 제공한다.

**동시성과 격리**

- 상호작용 락(interaction lease)은 **사용자 단위 머신 전체**다(`/tmp` 아래에 두므로 `AGENT_DESKTOP_HOME`이 달라도 같은 사용자는 공유한다). 한 데스크톱에서 입력은 한 번에 하나만 나간다.
- 따라서 병렬성은 "한 데스크톱에 에이전트를 늘리는 것"이 아니라 **데스크톱(컨테이너/샌드박스)을 늘리는 것**이다. 테넌트나 태스크당 데스크톱 1개가 자연스러운 단위다.
- 문서의 격리 서술: "The sandbox separates the desktop, not the network or the host." macOS VM 공급자는 신뢰할 수 없는 코드에는 "별도 머신이나 호스티드 샌드박스를 쓰라"고 명시한다.

**관측 데이터 회수**

- 세션, trace, 스크린샷은 게스트의 상태 루트(`~/.agent-desktop`)에 쌓인다. trace는 세션당 32 MiB, 이벤트 10만 개, 디렉터리 항목 4,096개 예산이 있고 초과분은 버려진다.
- 원격 게스트에서 trace를 꺼내오는 방법은 **어느 페이지에도 없다.** 우리가 설계해야 한다(`runCommand`나 `docker cp`로 내려받기는 추정이다).

**문서에 없는 것 (PoC에서 직접 재야 함)**

- Vercel Sandbox의 한도, 비용, 타임아웃, 병렬 개수
- 원격 호스트 운영의 공식 절차(문서는 "곧 제공"이라 쓴다)
- 다중 테넌트 격리 모델과 위협 모델(SECURITY.md는 취약점 신고 절차만 있다)
- Wayland 포인터 제스처, 키 홀드, Wayland 창 제어는 지원되지 않는다

**우리에게 의미 있는 사용처 (가설, 우리가 Chrome Extension인 점을 반영한 판단은 7.5장)**

| 사용처 | 이유 | 신뢰도 |
|---|---|---|
| 네이티브 파일 선택/저장 다이얼로그 | CDP 바깥. 업로드/다운로드 흐름에서 자주 막히는 지점 | 중간 |
| 브라우저의 권한 프롬프트, 인쇄 창, 인증서 선택 창 | 브라우저 크롬(UI)이 페이지 DOM 밖에 있다 | 중간 |
| 확장 프로그램 팝업, 브라우저 UI | 위와 같음. Chromium은 `--force-renderer-accessibility`가 필요 | 낮음 |
| 웹 앱이 아닌 업무 앱(Electron, GTK/Qt) | 접근성 트리가 있으면 같은 에이전트 루프로 처리 | 낮음~중간 |
| 서비스 쪽에서 "원격 데스크톱 작업"을 새 제품 영역으로 확장 | 사업 판단이 필요한 영역이므로 이 보고서는 기술적 가능성만 다룬다 | 낮음 |

**주의**

- Linux 접근성 지원은 Ubuntu 24.04 + Xvfb + openbox 같은 한정된 조합에서 검증됐다. 우리 서버 이미지와 다르면 앱별 접근성 노출(Qt, Chromium 플래그)부터 확인해야 한다.
- 열린 이슈에는 Windows와 macOS 버그가 많고 Linux 이슈는 상위 15건에 보이지 않았다. 그러나 이는 Linux 사용자가 적어서일 수도 있어 안정성의 증거로 쓰지 않는다.
- 문서 간 버전 표기가 어긋난다. macOS 페이지는 1.3.0을 말하고, Docker 가이드는 1.0.2를 쓰고, 변경 이력의 마지막은 1.0.1이다. 도입 전에 실제 릴리스 버전을 확인한다.

### 7.5 우리 배포 형태(Chrome Extension)에서 제어가 가능한가

**결론**: extension 단독으로는 데스크톱 제어가 불가능하다. 우리 서비스는 사용자 PC의 Chrome에 설치된 extension을 서버 에이전트가 원격 조종하는 형태(형태 A)로 확인되었다. 이 repo에는 프로덕션 서비스 코드가 없어서(`selector_collector` 계열은 별도의 레코더 extension이다) 구조는 대화로 확인한 내용에 따른다.

#### 형태 A: 사용자 PC의 Chrome에 extension이 설치되고, 서버의 에이전트가 원격 조종 (우리 서비스)

| 항목 | 내용 |
|---|---|
| extension이 하는 일 | 서버 에이전트의 명령을 받아 탭 DOM/CDP로 실행. 브라우저 샌드박스 안에서만 동작한다 |
| agent-desktop을 쓰려면 | extension은 OS 접근성 API를 호출할 수 없다. 로컬에 **Native Messaging 호스트**(Chrome이 실행하는 별도 바이너리)를 설치하고, 그 호스트가 `agent-desktop`을 부르는 구조가 필요하다 |
| 설치 비용 | OS별 설치 프로그램, 호스트 매니페스트 등록, 업데이트 경로, Web Store와 별개의 배포. extension 한 번 설치로 끝나던 흐름이 깨진다 |
| 권한 | macOS는 접근성 권한이 "agent-desktop을 실행한 앱"에 붙는다(문서). 호스트가 Chrome의 자식 프로세스라면 권한 주체가 Chrome이 될 가능성이 있다. 이 부분은 문서에서 확인하지 못한 **추정**이다 |
| 위험 | 서버가 사용자 PC 전체를 접근성 트리로 읽고 조작하게 된다. agent-desktop 자신도 snapshot·클립보드·스크린샷에 개인 정보가 들어갈 수 있다고 경고한다. 그 내용이 서버 LLM으로 흘러간다 |
| 판단 | **권장하지 않는다.** 브라우저 탭 하나를 조작하는 제품에서 데스크톱 전체 권한으로 확장하면 신뢰·심사·보안 부담이 이점보다 크다 |

대신 이 형태에서는 **CDP로 네이티브 UI를 우회**하는 쪽이 현실적이다.

- 파일 선택: CDP에 `Page.setInterceptFileChooserDialog`가 있다. 켜면 네이티브 다이얼로그가 뜨지 않고 `Page.fileChooserOpened` 이벤트가 발생해 프로토콜 클라이언트가 처리한다(Selenium 문서에 미러된 CDP 설명). extension에서 `chrome.debugger`로 이 메서드를 호출할 수 있는지는 **이번에 확인하지 못했다.** 확인 대상이다.
- 한계: Puppeteer 이슈에는 File System Access API(`window.chooseFileSystemEntries` 계열)로 연 다이얼로그는 이 인터셉트에 안 잡혔다는 보고가 있다. 그 구간은 CDP로 못 막을 수 있다.
- 권한 프롬프트(위치, 카메라 등), 인쇄 창, 인증서 선택 창 등은 CDP로 우회 가능한지 항목별로 따로 확인해야 한다. 이번에는 확인하지 못했다.

즉 형태 A에서 agent-desktop이 해결해 줄 "CDP 바깥 구간"은 생각보다 좁을 수 있고, 그 좁은 구간을 위해 네이티브 호스트를 들이는 것은 과하다.

#### 형태 B(서버 컨테이너에서 Chrome 실행)는 현재 해당 없음

우리 서비스는 형태 A이므로 이 보고서에서는 다루지 않는다. 훗날 클라우드 브라우저 형태를 도입하게 되면 7.4장의 Docker 패턴(Xvfb + openbox + D-Bus + AT-SPI, 헤드풀 Chromium, 같은 컨테이너의 agent-desktop)을 재평가한다. 그때 `--load-extension` 제거(브랜드 Chrome 137+) 같은 Chrome 정책 변경을 같이 확인한다.

#### 형태 A에서 가져갈 것

- 데스크톱 제어 자체를 도입하기 전에, **CDP로 해결 가능한 네이티브 UI 구간 목록**을 먼저 만든다. 이 목록의 남은 부분이 agent-desktop의 진짜 대상이다.
- 계약(disposition, 세션 네임스페이스, 읽기 전용 사후 관찰 등)은 형태와 무관하게 적용된다. 이쪽이 먼저고, 효과도 확실하다.

## 8. 실험 설계 제안

### 8.1 가설

- H1: `disposition`을 계약에 넣으면 에이전트의 **중복 실행 비율**(같은 부수효과 동작의 반복)이 줄어든다.
- H2: 오류에 `candidates`를 싣으면 모호한 ref 오류 이후의 **복구 성공률**이 오른다.
- H3: skeleton → drill-down 방식은 큰 페이지에서 **입력 토큰을 줄이면서** 성공률을 유지한다.
- H4: 세션 네임스페이스와 봉인은 다중 태스크 환경에서 **크로스 ref 오용**을 없앤다.
- H5 (수정): 네이티브 UI 구간(파일 다이얼로그, 권한 프롬프트, 인쇄 창 등) 중 상당수는 extension의 `chrome.debugger`/CDP로 **우회 가능**하며, 우회로 처리한 뒤 남는 구간은 전체 실패의 작은 비율이다. 이 가설이 맞으면 데스크톱 제어 도입은 보류한다. (서버향 데스크톱 컨테이너 + agent-desktop은 우리가 클라우드 브라우저 형태를 도입할 때에 한해 재평가한다.)

### 8.2 비교군

| 군 | 설명 |
|---|---|
| A | 현재 계약 (기준선) |
| B | A + `disposition`과 `details.kind` |
| C | B + `candidates` 동봉 |
| D | C + skeleton/drill-down 스냅샷 |

### 8.3 측정 지표

- 태스크 성공률
- 부수효과 동작의 중복 실행 횟수 (제출, 토글, 삭제)
- 오류 발생 후 복구까지 걸린 스텝 수
- 입력 토큰 수 (스냅샷 포함)
- 타임아웃 후 상태 불명확 건수와 그 처리 결과
- 크로스 세션 ref 사용 시도 건수

### 8.3-1 서버향 데스크톱 PoC (H5)

계약 실험(H1~H4)과 별도로, 가장 작은 단위로 가능성을 확인한다.

**0단계(PoC 전 필수): CDP 우회 가능 여부 목록 만들기.** 파일 선택, 권한 프롬프트, 인쇄, 인증서 선택, 다운로드 저장 창을 각각 `chrome.debugger`(extension) 또는 CDP(컨테이너 Chrome)로 우회할 수 있는지 먼저 확인한다. 우회되는 구간은 agent-desktop 대상에서 뺀다. 우리는 형태 A라서 이 0단계가 현재 실행할 실험의 전부이고, 아래 컨테이너 PoC(1~5)는 클라우드 브라우저 형태를 도입할 때를 위한 보류 설계다.

1. 공식 Docker 가이드대로 컨테이너를 만든다(Xvfb :99, openbox, D-Bus, `agent-desktop-run`). 이후 `docker exec`로 `launch`, `snapshot`, `click`이 도는지 확인한다.
2. 컨테이너 안에서 Chromium을 `--force-renderer-accessibility`로 띄우고 파일 업로드 다이얼로그를 열어, 접근성 트리로 파일을 선택할 수 있는지 본다.
3. 측정: 컨테이너 기동 시간, 첫 명령 지연(세션 기동 약 1초가 문서값), 명령당 지연, 컨테이너당 메모리, 병렬 N개 시 동작.
4. trace와 스크린샷을 컨테이너 밖으로 회수하는 방법을 정하고, 회수 파일에 개인 정보가 들어가는지 점검한다(trace의 스크린샷과 HTML export는 비식별화가 없다).
5. 통과 기준 예: 네이티브 다이얼로그 5종 중 4종 이상을 에이전트 루프로 완료. 실패 사유를 접근성 미노출, 포커스, 타이밍으로 분류한다.

### 8.4 데이터

- 기존 실행 로그에서 오류와 재시도 구간을 오프라인으로 뽑아, B 계약이었다면 어떻게 분류됐을지 **재분류만으로** 먼저 확인한다. 실제 서비스 변경 없이 가능한 가장 싼 1차 검증이다.

## 9. 리스크와 대응

| 리스크 | 대응 |
|---|---|
| `disposition` 분류가 틀리면 안전하지 않은 재시도를 `safe`로 표기 | 보수적 기본값(`unknown`)에서 시작하고(agent-desktop 소스도 `DeliveryDisposition`과 `RetryDisposition`의 기본값이 `Unknown`이다), `not_delivered`는 "입력이 닿지 않았다"가 확실한 경우만 부여 |
| 계약 필드 증가가 프롬프트 토큰을 늘림 | 빈 필드 생략 규칙, 오류 응답에만 `disposition` 포함 |
| 에이전트가 `message`를 계속 해석 | 지침에 "code와 disposition으로만 분기" 명시, 평가에서 위반 비율 측정 |
| trace에 개인 정보가 포함 | agent-desktop도 `--screenshots`는 비식별화가 없다고 경고한다. 우리는 마스킹 정책을 먼저 정의하고 기본값을 off로 둔다 |
| 계약 버전 필드가 있어도 클라이언트가 무시 | 불일치 시 거부하는 서버 측 검사 |
| extension이 사용자 PC에서 돌 때 데스크톱 제어를 붙이면 서버가 사용자 PC 전체를 보게 됨 | 도입하지 않는다. 필요한 구간은 CDP 우회로 해결하고, 데스크톱 제어는 클라우드 브라우저 형태를 도입할 때에 한해 재평가한다 |
| extension 로드 방식이 Chrome 정책 변경에 영향을 받음(브랜드 Chrome의 `--load-extension` 제거 보고) | Chromium/Chrome for Testing 또는 정책 기반 설치를 쓰고, 사용하는 Chrome 버전을 고정한 뒤 릴리스 노트로 확인한다 |
| 서버향 데스크톱은 테넌트당 데스크톱이 필요해 비용·기동 지연이 큼 | PoC에서 기동 시간과 메모리를 먼저 재고, 네이티브 UI가 필요한 태스크에서만 온디맨드로 띄운다 |
| 샌드박스는 데스크톱만 분리하고 네트워크/호스트는 분리하지 않음 | 네트워크 정책을 컨테이너/마이크로VM 수준에서 별도로 건다. 신뢰할 수 없는 콘텐츠는 호스티드 격리 환경에서만 연다 |
| 원격 운영이 공식적으로 "수동 설정"이고 trace 회수 방법이 문서에 없음 | 회수·정리 파이프라인을 직접 설계한다. 공식 원격 옵션이 나오면 재평가한다 |
| agent-desktop 자체가 빠르게 변함 | 이 보고서의 근거는 2026-11-25 시점의 문서와 저장소다. 채택 전에 해당 항목을 다시 확인한다 |
| 이 보고서의 우리 쪽 갭 추정이 실제 코드와 다를 수 있음 | 7장의 "우리 쪽 갭" 열은 8월 문서 기준의 추정이다. 구현 전에 현재 코드로 대조한다 |

## 10. 최종 판단 및 다음 액션

agent-desktop은 **계약 설계의 참고 사례**이면서 동시에 **브라우저 바깥 영역을 서버에서 다루는 후보 기술**이다. 오류 처분(`delivery × retry`), 증거 기반 ref 재식별, 읽기 전용 사후 관찰은 8월 보고서가 정한 방향을 구체화해 준다. 서버향 데스크톱 제어는 컨테이너/microVM에 가상 디스플레이와 접근성 버스를 올리는 방식으로 가능하다고 문서가 보여주지만, 원격 운영의 한도와 회수 절차가 비어 있다. 그리고 **우리 서비스는 사용자 PC의 Chrome에서 도는 extension(형태 A)**이라 이 패턴을 직접 쓸 수 없다. extension은 OS 접근성 API에 닿지 못하고, 네이티브 호스트를 들이면 서버가 사용자 PC 전체를 보게 되는 비용과 위험이 생긴다. 따라서 **데스크톱 제어는 도입하지 않고, 계약 개선과 CDP 우회에 집중**한다. 서버향 데스크톱 패턴은 향후 클라우드 브라우저 형태를 도입할 때를 위한 참고로 남긴다.

권장 다음 액션은 다음과 같다.

1. 현재 브라우저 도구의 오류와 재시도 로그를 샘플링해 `disposition` 5분류로 **오프라인 재분류**한다. (7장 #1, 8.4)
2. 오류 응답에 `details.kind`와 `candidates`를 추가하는 최소 스키마를 8월 계약 문서에 병합한다. (7장 #2)
3. "검증은 읽기 전용이며 동작을 반복하지 않는다"는 원칙을 계약에 명문화한다. (7장 #3)
4. 세션 단위로 스냅샷·ref 네임스페이스를 격리하는 안을 현재 서버 구조 기준으로 검토한다. (7장 #4)
5. 1~4의 효과가 확인되면 skeleton/drill-down 스냅샷과 trace HTML export를 추가한다. 이 둘은 비용이 크고 효과가 간접적이라 뒤로 둔다.
6. 8.3-1의 0단계로 **CDP 우회 가능 구간 목록**을 만든다. `chrome.debugger`로 `Page.setInterceptFileChooserDialog`를 쓸 수 있는지, 권한 프롬프트·인쇄 창·인증서 선택 창을 우회할 수 있는지부터 확인한다. 우리는 형태 A이므로 서버향 데스크톱 PoC는 **보류**한다. 클라우드 브라우저 형태를 도입할 때 재평가한다. 계약 작업(1~4)과는 독립이라 동시에 진행할 수 있다.
7. 이 보고서는 읽기 기반이라 실제 설치와 동작 체험이 빠져 있다. PoC에서 이를 함께 채운다.

## 검증 기록 (2026-11-25, 소스 코드 대조)

`vercel-labs/agent-desktop`(커밋 `ce2ddf0`, 2026-11-23)을 로컬에 클론해 보고서의 주장을 대조했다. 실행은 하지 않았고 소스만 읽었다.

| 주장 | 결과 | 근거 |
|---|---|---|
| 오류 코드 17개 | 일치 | `crates/core/src/response/error_code.rs` |
| `delivery` 5값, `retry` 3값 | 일치. 기본값은 둘 다 `Unknown` | `delivery_disposition.rs`, `retry_disposition.rs` |
| 봉투 버전 2.6 | 일치 | `output.rs`의 `ENVELOPE_VERSION` |
| `recovery` 전략 3종과 `retry_after_ms` 250 | 일치. 250은 `APP_UNRESPONSIVE`/`TIMEOUT`에만 붙고, `recovery`는 `retry`가 `safe`일 때만 생성된다 | `output.rs` |
| `recovery`에 `retryable`, `requires_fresh_snapshot` 포함 | 일치 | `recovery_hint.rs` |
| ref 형식 `@<snapshot_id>:eN`, 맨 `@eN` 거부 | 일치 | `refs/ref_token.rs` |
| ref 맵 1 MiB, 스냅샷 128개 보관 후 96개로 정리 | 일치 | `refs/mod.rs`, `refs/refs_store.rs` |
| batch 64개, 입력 1 MiB, 출력 4 MiB, 기본 60초 | 일치 | `src/batch/*`, `cli_args/batch.rs` |
| trace 세션당 32 MiB, 10만 이벤트, 디렉터리 4,096개 | 일치 | `trace/trace_write_budget.rs` |
| 세션 id `run-<ms>-<pid>-<n>` | 일치 | `session/mod.rs` |
| 상호작용 락 위치 `/tmp`(Unix) | 일치 | `session/interaction_lease.rs` |
| `details.kind` 값(`saved_ref_absent`, `saved_ref_ambiguous`, `identity_not_unique`, `retained_object_stale`, `resolution_identity_unknown`, `session_ended`, `locator_incomplete`, `cdp_*`) | 모두 소스에 존재 | `crates`, `src` 전체 |
| `post_action_observation` outcome 7종 | 모두 소스에 존재 | 같음 |
| 명령 61개, 그중 `key-down/up`, `mouse-down/up` 거부 | 명령 이름 61개는 일치. 4개가 `CommandMetadata`에서 별도 표시됨 | `src/cli/mod.rs` |
| 후보 최대 10개 | 로케이터 모호성, 윈도우, 앱 조회에서 일치 | `cardinality.rs`, `window_lookup.rs`, `app_lookup.rs` |
| Rust 툴체인 1.89.0 | 일치 | `rust-toolchain.toml` |
| `--skeleton` 깊이 3 제한 | 일치 | `commands/snapshot.rs` |

**수정한 항목**: 후보 동봉 범위(로케이터 모호성 포함으로 확장), `--max-depth` 최대 50의 출처(코드에서는 로케이터 순회의 `MAX_RAW_DEPTH` 50만 확인, 스냅샷 최대값은 문서 기준으로 표기).

**문서 기준으로만 확인된 항목(코드 미확인)**: 플랫폼 최소 버전, macOS VM 2개 제한과 `sandbox exec` 300초, Linux 세션 요건(Xvfb, openbox, AT-SPI), Docker 가이드 내용, batch 타임아웃 최대 86,400,000ms, 스타/포크/이슈 수.

**웹 자료로 확인한 항목**: Chrome 137 `--load-extension` 제거는 PSA 스레드로 확인(브랜드 Chrome 한정, Chromium과 Chrome for Testing은 유지). 같은 스레드가 자동화 대안으로 WebDriver BiDi를 언급한다.

## 참고 자료

공식:

- [GitHub vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop)
- [agent-desktop 문서 (agent-browser.dev/desktop)](https://agent-browser.dev/desktop)
- [JSON output](https://agent-browser.dev/desktop/json-output)
- [Errors and recovery](https://agent-browser.dev/desktop/errors-and-recovery)
- [Snapshots and refs](https://agent-browser.dev/desktop/snapshots-and-refs)
- [Sessions](https://agent-browser.dev/desktop/sessions)
- [Batch](https://agent-browser.dev/desktop/commands/batch)
- [Sandboxes](https://agent-browser.dev/desktop/sandboxes)
- [macOS 플랫폼](https://agent-browser.dev/desktop/platforms/macos)
- [Linux 플랫폼](https://agent-browser.dev/desktop/platforms/linux)
- [Docker 컨테이너 가이드](https://agent-browser.dev/desktop/guides/docker-container)
- [Vercel Sandbox](https://agent-browser.dev/desktop/sandboxes/vercel-sandbox)
- [macOS 샌드박스](https://agent-browser.dev/desktop/sandboxes/macos)
- [Headed 모드 가이드](https://agent-browser.dev/desktop/guides/headed-mode)
- [Traces 가이드](https://agent-browser.dev/desktop/guides/traces)
- [Configuration](https://agent-browser.dev/desktop/configuration)
- [Changelog](https://agent-browser.dev/desktop/changelog)
- [SECURITY.md](https://github.com/vercel-labs/agent-desktop/blob/main/SECURITY.md)

Chrome 관련 (7.5장, 검색 요약 기반이라 재확인 필요):

- [CDP `Page.setInterceptFileChooserDialog` 설명 (Selenium 문서 미러)](https://www.selenium.dev/selenium/docs/api/dotnet/webdriver/OpenQA.Selenium.DevTools.V152.Page.SetInterceptFileChooserDialogCommandSettings.html)
- [Puppeteer 이슈: File System Access API로 연 chooser는 인터셉트되지 않음](https://lightrun.com/answers/puppeteer-puppeteer-unable-to-intercept-filechooser-when-invoked-from-windowchoosefilesystementries)
- [Chrome new headless 문서](https://developer.chrome.com/articles/new-headless)
- [PSA: 브랜드 Chrome에서 `--load-extension` 제거](https://groups.google.com/a/chromium.org/g/chromium-extensions/c/1-g8EFx2BBY)

해설과 기사 (2차 자료, 수치는 불일치):

- [MarkTechPost](https://www.marktechpost.com/2026/10/31/vercel-labs-agent-desktop-computer-use/)
- [AgentConn](https://agentconn.com/blog/vercel-agent-desktop-computer-use-land-grab/)
- [aicybr](https://aicybr.com/blog/vercel-agent-desktop-accessibility-tree-ai-agent-cli-setup-security)
- [explainx](https://explainx.ai/blog/vercel-agent-desktop-accessibility-tree-computer-use-cli-2026)
- [Flavio Copes](https://flaviocopes.com/agent-desktop)
- [Korben](https://korben.info/en/agent-desktop-controls-your-apps-without-looking-at-screen.html)
- [tilnote](https://tilnote.io/pages/6ae5cbf65b751c3bb91f44f0)
- [braindetox](https://braindetox.kr/posts/vercel_agent_desktop_cli.html)

내부 문서:

- [브라우저 Grounding 및 Tool 실행 계약 재검토](../august/browser-grounding-tool-contract-review.md)
- [agent-browser 보고서 요약](../march/[260303]agent-browser_report/00_overview/summary.md)
- [DeepSeek Engram 아이디어 보고서](../sep/deepseek-engram-browser-agent-idea-report.md)
