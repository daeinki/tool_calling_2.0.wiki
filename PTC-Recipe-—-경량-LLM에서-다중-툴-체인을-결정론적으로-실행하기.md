# PTC Recipe — 경량 LLM에서 다중 툴 체인을 결정론적으로 실행하기

- 작성일: 2026-09-11
- 기준 브랜치: `dev/inki.dae/code_run_ptc_dsl` (`c86336b3`)
- 상태: **설계 제안 (미구현)** — code-reviewer 1·2차 리뷰 반영본
- 관련 문서:
  [`plan/2026-09-09-code-run-dsl-backend.md`](plan/2026-09-09-code-run-dsl-backend.md)
  (DSL 백엔드 구현 계획, §7 보안 후속),
  [`code_run_tools_policy.md`](code_run_tools_policy.md) (admission 정책 근거)
- 표기: 이 문서에서 `§N`은 **계획 문서**의 절 번호다. 이 문서의 절은 `N절` 또는
  `N.M`으로 쓴다.

## 1. 문제

에이전트는 수십 개의 SKILL, CLI, MCP 툴을 쓴다. 토큰을 줄이고 선택 정확도를 높이기
위해, 경량 LLM이 사용자 발화에서 키워드를 뽑고 캐시된 툴 중 관련 있는 것을 검색해
고른다. 두 개 이상의 툴을 이어서 실행할 때는 `code_run`(backend = `dsl`,
`tinicore::ptc_dsl`)으로 LLM이 DSL 프로그램을 작성한다.

LLM이 매우 가벼워서 두 가지 문제가 생긴다.

1. **툴 선택 정확도가 낮다.** LLM이 만든 키워드의 품질이 검색 결과를 좌우한다.
2. **다중 툴 실행이 실패한다.** 툴을 둘 이상 이을 때 LLM이 파라미터를 잘못 골라,
   생성된 프로그램이 실행 중 오류로 끝난다.

목표는 **두 개 이상의 툴을 연속 실행할 때 LLM에 의존하지 않고, 코드로 결정론적으로
실행하는 것**이다.

## 2. 핵심 원칙

LLM에게 프로그램을 쓰게 하지 않는다. LLM의 일은 두 가지로 제한한다.

1. 짧은 후보 목록에서 하나를 고른다(해당 없음 포함).
2. 사용자 발화에 있는 표현을 그대로 슬롯에 채운다.

| 결정 | 지금 | 제안 |
| --- | --- | --- |
| 사용자 의도 파악 | LLM | LLM (후보 중 선택하는 객관식) |
| 사용자가 말한 값 추출("넷플릭스", "30") | LLM | LLM (발화 속 표현 그대로만) |
| 어떤 툴을 어떤 순서로 쓸지 | LLM (키워드 → 검색 → 코드 작성) | Recipe (데이터) |
| 툴 A 출력을 툴 B 입력으로 연결 | LLM이 DSL로 작성 | Recipe 본문 (사전 작성·검증) |
| 파라미터 이름·타입·ID | LLM | 스키마 검증과 resolver (코드) |
| 반복·분기·실패 처리 | LLM이 DSL로 작성 | 실행기가 처리하고 결과·실패 문장까지 만듦 (코드) |

여기서 나오는 세 가지 규칙:

- 툴 사이의 데이터 전달은 LLM을 거치지 않는다.
- LLM은 ID, enum 값, 변환된 값을 만들지 않는다. 식별자는 resolver가 찾는다.
- 모르는 값은 추측하지 않는다. 결정할 수 없으면 태그된 실패로 끝내거나 사용자에게
  되묻는다.

## 3. 근거

### 3.1 측정과 실패 기록

- **PTC 라이브 측정** (`dev/inki.dae/tool_calling_2.0` 브랜치의
  `project/docs/daemon/ptc.md`)
  - 모델이 알아낼 수 없는 정보(`wireName`, `outputSchema`)를 넣어 주자 첫 시도
    실패가 사라졌다.
  - 금지 목록은 효과가 없었다. 목록에 적힌 형태를 약한 모델이 첫 시도에서 그대로
    썼다.
  - 워크드 예제는 변수명까지 그대로 복사됐다.
  - 즉 약한 모델은 새 코드를 쓰는 것보다 주어진 것을 고르거나 복사하는 것을 훨씬
    잘한다.
  - 40개 항목 집계에서 순차 호출(baseline)은 10회 중 3회 총합을 틀렸고, PTC는
    0회였다(툴 호출 42회 대 2회). 누적 계산은 LLM 문맥보다 프로그램이 정확하다.
    단 모델 2종, 셀당 n=10, mock 서버 한 대에서 얻은 수치다.
- **code_run 실패 분석** (`dev/inki-dae/code_run_updated` 브랜치의
  `project/docs/why_code_run_fail.md`): 실패는 모두 모델이 알 수 없는 정보를
  추측한 유형이었다. 검색 쿼리에 콘텐츠 단어를 넣고, `wireName`을 호출 이름으로
  오인하고, 결과 필드명을 추측(`.result`)했다.
- **태그된 실패와 조용한 오답은 성질이 다르다.** `PARSE_ERROR`/`VALIDATION_REJECT`
  같은 태그가 붙은 실패는 모델에게 돌아가 재시도로 복구된다. 태그 없이 틀린 값으로
  끝난 실행만 아무도 잡지 못하고 최종 답이 된다. **이 설계의 자동화는 모두 이 구분을
  유지해야 한다** — 태그된 실패를 조용한 오답으로 바꾸는 편의 기능은 채택하지 않는다.

### 3.2 선례

L0 fast-path(`crates/argot-host-tv/src/fastpath/`)는 LLM 없이 발화를 frame으로
매칭해 툴을 실행하고, 정의는 데이터 파일(`fastpath-tool-defs.json`)에 둔다.
Recipe는 이 구조를 여러 단계로 일반화한 것이다.

## 4. 현재 구조에서 확인한 사실

| # | 사실 | 근거 |
| --- | --- | --- |
| F1 | DSL 엔진이 vendored tinicore 안에 있다. 문법이나 builtin을 바꾸면 tini 수정이다(`split`처럼 개발자 승인 후 upstream 기여 대상). argot은 공개 API만 쓴다. | `tini/tinicore/src/ptc_dsl/mod.rs` |
| F2 | 스크립트 안의 호출은 공유 script gate에서 인자 스키마 검증(`E_INVALID_ARGS`)을 받는다. 다만 호출 시점에 검사하고, DSL에 try/except가 없어 실행 전체가 중단된다. 수리는 하지 않는다. | `crates/argot-daemon/src/tools/code_run_dsl/sink.rs:157`, `tini/tinicore/src/tools/script_dispatch.rs:774,792` |
| F3 | MCP gateway 스키마의 `args`는 자유형 object라, MCP 툴의 실제 인자는 호스트 어디에서도 검증되지 않는다. | `tini/tinicore/src/mcp/wrapper.rs:327` |
| F4 | 툴 출력 전체를 JSON으로 파싱하므로 MCP 결과가 `content`/`structuredContent` 원형 그대로 스크립트에 들어온다. | `code_run_dsl/value.rs:73` |
| F5 | MCP 툴이 `isError: true`로 오류를 알려도 아무 곳에서도 실패로 처리하지 않는다. 스크립트는 툴 오류를 성공한 값으로 받는다. | `tini/tinicore/src/tools/registry/execution.rs:517-525,579` |
| F6 | 엔진은 단항 `-`를 지원하지만, 툴 설명은 "unary minus 불가, `0 - 1`로 써라"라고 가르친다. | `ptc_dsl/ast.rs:130`, `ptc_dsl/parser.rs:228`, `code_run_dsl/mod.rs:60` |
| F7 | `with_max_steps`를 호출하는 곳이 없고, 마감 시간 검사는 `ChannelSink::call` 안에만 있다. 툴을 부르지 않는 프로그램은 한도 밖에 있다. | `crates/` 전체 검색, 계획 문서 §7 HIGH |
| F8 | 부팅 때 MCP bridge의 구체 타입이 `Arc<dyn Hand>`로 바뀌어 사라진다. `McpBridge::tools_for_server`를 code_run 경로에서 부를 수 없다. | `crates/argot-daemon/src/mcp/mod.rs:211`, `boot/runtime.rs:121`, `tini/tinicore/src/mcp/bridge.rs:2032` |
| F9 | validator 카탈로그는 `executor.list_tool_defs()`에서 만든다. "validator를 통과한 이름은 반드시 디스패치 가능"이라는 단일 기준이 현재의 안전 근거다. | `code_run_dsl/mod.rs:201` 직전 |
| F10 | 메인 턴의 `ctx.tool_executor`(`AdmittedExecutor`)를 code_run만 쓰는 게 아니다. JS skill의 `api.tool.invoke`, device search engine 같은 재진입 표면도 같은 통로를 쓴다. | `crates/argot-daemon/src/turn/mod.rs:864`, `tini/tinicore/src/tools/registry_view.rs:654`, `tini/tinicore/src/search/engine.rs:159` |
| F11 | `Interpreter`에는 변수를 미리 넣는 API가 없다(env는 private). `Stmt::Assign`은 공개 필드라 밖에서 만들 수 있다. `ns.field(...)` 호출은 `"ns.field"`라는 이름으로 sink에 전달된다. builtin은 `split` 하나뿐이다. | `ptc_dsl/interp.rs:91,127,135-165`, `ptc_dsl/ast.rs:21,155` |
| F12 | gateway 검색의 `score_tool`은 BM25가 아니라 부분문자열 가중합이다(IDF 없음). gateway hand는 사용자 발화를 볼 수 없다. | `bridge.rs:3408`, `crates/argot-daemon/src/mcp/gateway_policy.rs:108` |
| F13 | 계획 문서 §7의 CRITICAL(MCP `action="call"`을 통한 read-then-exfiltrate)과 HIGH(메모리 폭발)를 닫기 전에는 `[tools.code_run] enabled = true`를 금지한다. | 계획 문서 §7 |
| F14 | argot은 tinicore의 임베딩 기반 툴 선택기를 배선하지 않았다. 턴마다 LLM에 보낼 툴은 기본 선택기가 고른다: 발화 원문과 각 ToolDef의 `keywords`(대소문자 무시 정규식)를 대조해 namespace를 활성화하고, 툴 단위로는 keywords/name/brief가 현재 입력과 맞는 툴을 우선한다. 나머지는 discoverable로 남아 `tool_search`로 불러올 수 있다. | `tini/tinicore/src/tools/selector.rs:104,176-205,330-360`, `tini/tinicore/src/prompt/build.rs:7056`, `crates/` 전체 검색(임베딩 선택기 배선 없음) |
| F15 | L0 fast-path의 슬롯 추출기는 percent, duration, clocktime, bool 네 가지뿐이라 자유 텍스트 슬롯은 추출할 수 없다. frame이 부르는 툴은 main surface에 있어야 하고 승인이 필요 없어야 한다. | `tini/tinicore/src/triage/utterance/extract.rs:1`, `matcher.rs:235-268`, `crates/argot-host/src/lib.rs:856-867` |
| F16 | orchestrator는 LLM이 준 툴 인자를 ToolDef의 `parameters`로 검증한 뒤에 툴을 실행한다. recipe의 슬롯 스키마 검증은 여기서 이미 이뤄진다. | `tini/tinicore/src/tools/tool_orchestrator/execution.rs:1414` |
| F17 | agent loop은 턴을 시작할 때 `ctx.current_user_message`를 가장 최근 사용자 메시지로 채운다. fast-path의 숫자·시간 추출 함수(`parse_number`, `parse_percent`, `parse_duration` 등)는 공개 API다. | `tini/tinicore/src/agent/loop_.rs:1680`, `tini/tinicore/src/context.rs:867`, `tini/tinicore/src/triage/utterance/extract.rs:220,256,286` |
| F18 | tinicore에는 툴 결과만으로 턴을 끝내는 장치가 없다. ToolDef와 ToolResult에 그런 필드가 없으므로, 툴 결과가 나오면 agent loop이 LLM을 다시 부른다. | `tini/tinicore/src/types/tool.rs`(ToolDef, ToolResult 정의) |
| F19 | 승인 여부는 `ApprovalMode`로 정해진다. `Never`는 항상 승인 없이 실행하고, `Auto`는 action type에 따라 Read/Search/Help면 허용·Write/Edit/Delete/Execute면 승인을 묻는다(`ActionType::requires_default_approval()`). `Required`/`RequiredGlobal`/`Always`는 승인을 묻는다(`ApprovalMode::requires_approval_handler()`). 두 판정 함수 모두 공개 API다. | `tini/tinicore/src/types/tool.rs:43,64-89` |
| F20 | argot의 승인 정책은 upstream 기본값과 다르다. `bash_run`은 **모든 조건에서 `Never`**, `file_write`/`file_edit`은 tsr 샌드박스 안에서 `Never`, `notify_user`는 `Never`다. 레지스트리에 등록된 ToolDef에는 이 정책이 이미 반영되어 있다. 헤드리스 실행이 금지된 툴 목록은 따로 있다. | `crates/argot-daemon/src/tools/approval_policy.rs:1-20`, `crates/argot-daemon/src/agent_config.rs:45` |

## 5. 전체 구조

```
발화 ─┬─ Tier 0: L0 fast-path (기존, 단일 툴, LLM 없음 — recipe 툴도 호출 가능, 9.4)
      ├─ Tier 1: Recipe (신규, 핵심)
      │    ① tinicore 선택기가 발화↔keywords로 recipe 툴 정의를 목록에 포함 (9절)
      │    ② LLM: 목록에서 function call로 하나 선택(또는 안 부름) + 슬롯 채우기
      │    ③ 코드: 슬롯 스키마 검증, 발화 대조, resolver로 ID 해석
      │    ④ 사전 작성된 DSL 본문을 결정론적으로 실행          (D)
      │    ⑤ 결과 문장을 LLM이 사용자에게 전달 (10.6)
      └─ Tier 2: 자유형 code_run / ReAct (기존, 롱테일)
           └─ 결정론적 가드레일 추가                        (E, B, A, C)
```

## 6. 제안 항목

### S0. 선결 조건 — 실행 한도 (계획 문서 §7 HIGH)

- 공개 API로 바로 할 수 있는 것: `Interpreter::with_max_steps(N)`과
  `with_max_tool_calls(...)`를 명시적으로 설정한다.
- 인터프리터 내부 변경이 필요할 수 있어 upstream 논의가 필요한 것: 누적 값 크기
  상한, step 루프에서 확인하는 취소 플래그.
- Recipe도 같은 인터프리터를 쓰므로 이 문제를 그대로 물려받는다. 모든 단계의
  전제다.

### E. 툴 설명 정정 (argot만 수정)

- 단항 `-` 금지 문구를 삭제한다(F6). 지금은 모델에게 틀린 것을 가르친다.
- 금지 목록은 측정에서 효과가 없었으므로 줄인다. 대신 모델이 알아낼 수 없는
  정보를 넣는다(예: B 이후의 MCP 결과 형태).

### B. MCP 결과 정규화와 `isError` 처리 (argot만 수정)

gateway `action="call"` 결과에만 적용한다(`action="search"` 결과는 그대로 둔다).

1. `isError: true`이면 태그된 실패로 실행을 중단하고, 서버의 오류 메시지를 담는다(F5).
2. `structuredContent`가 있으면 그 값을 넘긴다.
3. 없으면 text content를 JSON으로 파싱한 값을 넘긴다.
4. JSON이 아니면 text 문자열을 넘긴다(text part가 여럿이면 이어 붙인다).
5. text가 아닌 content(이미지 등)만 있으면 원형을 유지한다.

- 위치: `code_run_dsl/sink.rs`의 `dispatch` 결과 처리 또는 `value.rs`.
- 효과: 조용한 실패(F5)가 없어지고 필드명 추측이 필요 없어진다. admission 표면은
  넓어지지 않고, 오히려 오류가 드러난다.

### A. 인자 검증과 "값의 의미를 바꾸지 않는" 수리 (리뷰 반영으로 범위 축소)

**실행 전 정적 검사.** `validate` 직후 AST를 한 번 더 순회한다. 로컬 툴 호출의
리터럴 kwarg를 `get_tool_def(name).parameters`와 대조하고, 공개 함수
`validate_call_args`를 재사용해 검증 규칙을 하나로 유지한다. 첫 호출이 나가기
전에 거부되므로 부분 실행이 생기지 않는다.

**MCP 툴 인자**는 C가 들어가면 기존 gate가 자동으로 검증한다(C 참고). C 이전에는
스키마를 가져오려면 bridge 핸들이 필요하므로(F8), MCP 인자 검사는 C와 함께 한다.

**자동 수리는 값의 의미를 바꾸지 않는 것만** 적용한다.

| 허용 | 금지 |
| --- | --- |
| 키 표기 정규화 — 정규화한 결과가 스키마 키 하나와 정확히 일치할 때만 (`repo_name`/`RepoName` → `repoName`) | enum 근사 매칭 (`"kelvin"` → `"fahrenheit"`처럼 의도적으로 다른 값을 바꿀 수 있음) |
| 손실 없는 타입 변환 — 스키마가 number/integer/boolean일 때 `"30"` → `30`, `"true"` → `true` | 편집 거리 기반 근사 키 치환 |
| | 모르는 키 조용히 삭제 (오타 인자가 사라져 기본값으로 실행됨) |
| | 기본값 주입 (서버가 적용할 일) |

- 적용한 수리는 실행 결과의 `data`와 trace 로그에 남긴다. 감사와 측정을 위해서다.
- 수리할 수 없으면 `VALIDATION_REJECT`와 함께 해당 툴의 inputSchema를 돌려준다.
  정보 제공은 측정에서 효과가 확인됐다.

### C. code_run 전용 표면 executor와 MCP 툴별 가상 정의 (평탄화 재설계)

**리뷰 지적.** C(`server.tool(...)` 평탄화)와 D(`util.*` 헬퍼)를 별도 카탈로그로
구현하면 validator와 executor의 단일 기준(F9)이 깨진다. 두 카탈로그가 어긋나는 순간
보안 구멍이 된다.

**재설계.** 공유 `AdmittedExecutor`를 직접 확장하지 않는다. 그렇게 하면 JS
skill의 `api.tool.invoke`와 search engine에도 가상 툴이 노출된다(F10). 대신
**code_run 전용 래퍼 executor**(가칭 `DslSurface`)를 두고, validator 카탈로그와
디스패치 모두 이 래퍼 하나를 기준으로 삼는다. code_run 안에서는 단일 기준이
유지되고, 다른 재진입 표면에는 영향이 없다. `DslSurface`의 안쪽 executor는 기존
`AdmittedExecutor`이므로, 로컬 툴은 지금처럼 읽기 전용(Read/Search/Help)만
통과한다. recipe가 쓰는 `RecipeSurface`는 안쪽 executor가 다를 수 있다(D의 공급원별
admission).

`DslSurface`가 하는 일:

- `list_tool_defs()`: 안쪽 executor의 정의에 더해, MCP 툴별 가상 정의
  `<server>.<tool>`(parameters = MCP inputSchema)와 D의 `util.*` 정의를 노출한다.
- `get_tool_def(name)`: 가상 정의를 돌려준다. 기존 gate가 `validate_call_args`로
  MCP 툴 인자를 자동으로 검증하게 된다(F3의 공백이 메워짐, 새 검증기 불필요).
- `execute("<server>.<tool>", args)`: 안쪽 executor에
  `mcp_<server>_search(action="call", tool, args)`로 번역해 넘긴다.
  `AdmittedExecutor`, 운영자 allow-list, bridge 게이트를 그대로 지나므로 호출
  가능한 표면은 넓어지지 않는다.
- 스크립트에서 `mcp_*_search(action="call")`를 직접 쓰는 것은 거부한다.
  `action="search"`는 유지한다.

**노출 대상.** autoApprove 서버의 툴 중 읽기 전용이 선언된 것만 노출한다
(`_meta.argo.is_read_only`가 우선이고 없으면 `readOnlyHint`, `destructiveHint`와
모순되면 제외 — PTC의 편입 판별 규칙과 같다).

**스키마 출처(F8 해결).** `load_bridge`가 타입을 소거하기 전의 `Arc<McpBridge>`를
따로 반환하게 하고, code_run 도구가 생성될 때 이 핸들과 `Arc<AdmittedExecutor>`를
**소유**하게 한다. 이는 계획 문서 §7 MEDIUM("배선이 구조적으로 강제되지 않는다")의
권고와 같은 방향이라 함께 처리한다. 가상 정의는 실행할 때마다 캐시 스냅숏으로
조립한다. 캐시가 비어 있으면 가상 정의도 없다.

**보안의 한계.** 읽기 전용 MCP 툴이라도 인자(예: 질문 텍스트)를 통해 데이터가
원격 서버로 나갈 수 있다. C는 §7 CRITICAL 대응 중 "툴 단위 allowlist" 부분만
담당하고, `file_read` 경로 봉쇄(broker 배선 또는 경로 접두사 거부)는 따로 필요하다.

### D. Recipe — 파라미터화된 사전 작성 DSL 프로그램

Recipe는 **메타데이터와 DSL 본문**으로 이루어진다. LLM에게는 슬롯이 평평하게
나열된 가상 툴 하나로 보이므로, 여러 툴의 조합이 단일 function call이 된다. 경량
모델이 가장 많이 학습한 형태다.

```yaml
# 예시 — 툴 이름은 설명용 가상의 이름
id: tv.play_content_on_app
expose_as: play_content          # LLM에게 보이는 가상 툴 이름
description: 지정한 앱에서 콘텐츠를 찾아 재생한다
examples:                        # keywords·brief 생성용 (9.2)
  - 넷플릭스에서 오징어게임 틀어줘
  - play Stranger Things on Netflix
slots:
  app_name:                                     # 발화에 있는 표현 그대로
    type: string
    grounded: true
    aliases: { "넷플릭스": "Netflix", "유튜브": "YouTube" }   # 발화 표현 → 표준 표기
  title: { type: string, grounded: true }
on_error:
  E_NO_MATCH:  "'{{app_name}}' 앱을 찾지 못했어요"
  E_AMBIGUOUS: "어느 앱을 말씀하시는 건가요? {{candidates}}"
body: |
  apps = app_list()
  app_id = util.pick(items=apps.apps, field="name", like=app_name, take="id")
  hits = content_search(app_id=app_id, query=title)
  first = util.first(list=hits.items)
  content_play(content_id=first.id)          # 쓰기(동작)는 맨 끝에 한 번
  emit("재생을 시작했어요: " + first.title)
```

**실행 과정(요약).** 로드할 때 본문을 파싱하고 정적으로 검증해 둔다. 호출되면 슬롯
스키마 검증 → 발화 대조 → 별칭 적용 → 슬롯 주입(`Stmt::Assign`) → 한도를 건
인터프리터로 실행 → 결과 또는 실패 문장 생성 순으로 진행한다. 결과 문장은 마지막
LLM 호출이 사용자에게 전달한다 — tinicore에는 툴 결과만으로 턴을 끝내는 장치가
없다(F18). 호출 경로와 단계별 세부는 10절에 정리했다.

**`util.*` 헬퍼** (`first`, `len`, `pick` 등)는 `DslSurface`의 가상 정의로 노출하고
프로세스 안에서 처리한다. 다른 방법은 `split`처럼 upstream builtin으로 올리는
것이다(열린 질문 2).

**resolver(`util.pick`)에도 A의 원칙을 적용한다.** 사용자 표현을 식별자로 바꾸는
fuzzy 매칭은 그 자체로 "값을 고르는" 행위다. 기준을 넘는 **유일한 최적 후보**가
있을 때만 해석하고, 후보가 여럿이면 `E_AMBIGUOUS`, 없으면 `E_NO_MATCH`로 끝낸다.
절대 추측하지 않는다. 한글·영문처럼 표기 체계가 다른 차이("넷플릭스" ↔ "Netflix")는
fuzzy 매칭으로 풀리지 않으므로, 슬롯의 `aliases` 표나 목록의 현지화된 이름 필드로
해결한다(10.2).

**작성 규칙 — 쓰기(동작)는 맨 끝에 한 번.** 실행은 첫 실패에서 중단되고 앞서 실행한
단계를 되돌리지 않는다(10.4). 그래서 읽기와 계산을 모두 먼저 하고, 부작용이 있는
호출은 본문 맨 끝에 한 번만 둔다. 중간에 실패해도 반쯤 실행된 부작용이 남지 않는다.

로더가 이 규칙을 정적으로 검사한다. 호출이 **최상위 문장에만 있지 않고 다른 호출의
인자 안에도 숨을 수 있으므로**(`g(x=content_play())`), 검사는 validator의
`check_expr`와 같은 재귀 구조로 AST를 **평가 순서대로** 훑는다.

- 문장은 위에서 아래로, 호출은 인자 표현식을 먼저 본다. 인터프리터가 인자를 먼저
  평가하기 때문이다. dict·list 리터럴의 값과 `for`·`if` 본문도 들어간다. 분기는
  보수적으로 텍스트 순서대로 본다.
- 이렇게 늘어놓은 호출 목록에서 다음을 거부한다.
  - 쓰기 호출이 둘 이상이다.
  - 쓰기 호출이 `for` 본문 안에 있다.
  - 쓰기 호출 뒤에 다른 툴 호출이나 `util.*` 호출이 온다. `g(x=content_play())`는
    바깥 호출 `g`가 쓰기 뒤에 평가되므로 여기에 걸린다. `util.*`까지 막는 이유는,
    쓰기 뒤에 `util.*`가 실패하면 동작은 이미 일어났는데 실패로 보고되기 때문이다.
- 쓰기 뒤에는 `emit`과 순수 표현식(문자열 조립 등)만 올 수 있다. `if` 안의 쓰기
  하나는 허용한다.
- "쓰기"는 해당 툴 정의의 `action_type.requires_default_approval()`이 참인 툴(F19),
  그리고 읽기 전용이 선언되지 않은 MCP 툴이다.
- 테스트 케이스: 쓰기 두 번, `for` 안의 쓰기, 쓰기 뒤의 툴·`util.*` 호출, 인자 안에
  숨은 쓰기(모두 거부), `if` 안의 쓰기 하나(허용).

**admission — 공급원별로 다르다.** recipe가 쓸 수 있는 툴의 범위는 그 recipe가 사람
리뷰를 거쳤는지로 정한다. D의 보안 논거("리뷰를 거친 고정 프로그램")는 빌드 타임
리뷰를 전제로 하기 때문이다.

| 공급원 | admission | `RecipeSurface`의 안쪽 executor |
| --- | --- | --- |
| 제품 recipe (빌드 타임 테스트와 사람 리뷰를 거침, 7.2·7.3) | "1.0 동등성" | `RecipeAdmittedExecutor` (아래 기준) |
| 운영자 recipe, SKILL 동봉 recipe (빌드 타임 리뷰 없음) | 자유형 code_run과 같은 표면(읽기 전용 + gateway) | 기존 `AdmittedExecutor` |

**"1.0 동등성"의 판정 기준 (`RecipeAdmittedExecutor`).** 메인 루프에서 승인 없이
실행되는 툴만 허용하되, 승인 여부와 무관하게 위험한 툴은 뺀다. 툴이 다음을 **모두**
만족해야 한다.

1. **메인 루프에서 승인 없이 실행된다.** 레지스트리에 등록된 정의의 `approval_mode`가
   `Never`이거나, `Auto`이면서 `action_type.requires_default_approval()`이 거짓이다
   (F19). `Required`/`RequiredGlobal`/`Always`는 제외한다. `Auto`를 무조건 허용하면
   안 된다 — `Auto`는 action type이 쓰기·실행이면 승인을 묻는다. 레지스트리의 정의에는
   argot 승인 정책(F20)이 이미 반영되어 있으므로 그 값을 그대로 쓴다.
2. **셸 실행 툴이 아니다.** `bash_run`은 argot 정책상 모든 조건에서 승인 없이
   실행되지만(F20) 제외한다. 명령 문자열에 슬롯 값이 섞이면 명령 주입이 되며, 이는
   승인 여부와 무관한 위험이다.
3. **외부 송신 네임스페이스가 아니다.** `AdmittedExecutor`와 같은 egress 목록
   (`http`, `crates/argot-daemon/src/tools/code_run_admission.rs:62`)을 뺀다.
4. **헤드리스 실행 금지 툴이 아니다**(F20의 `HEADLESS_DISALLOWED_TOOLS`). 공유 gate도
   집행하지만 로드 단계에서 미리 거부한다.
5. **재진입 툴이 아니다.** `code_run`, 다른 recipe 툴, `recipe_run`은 뺀다.
6. **MCP 단계는 autoApprove 서버의 툴만** 쓴다. 메인 루프에서 승인 없이 도는 것과 같은
   조건이다.

`file_write`/`file_edit`는 tsr 샌드박스 안에서만 조건 1을 만족한다(F20). 그래서 같은
recipe라도 기기 환경에 따라 로드 결과가 달라질 수 있고, 로더는 비활성화 사유를
부팅 로그에 남긴다.

**recipe 툴 자신의 정책 필드.** 모든 단계가 위 기준을 통과하므로, recipe 호출 자체도
승인 없이 실행되어야 1.0과 같다. 그래서 로더는 `approval_mode = Never`로 명시한다.
`Auto`로 두면 `action_type`이 쓰기일 때 orchestrator가 recipe 호출마다 승인을
묻는다(F19). `action_type`은 단계 중 가장 강한 것을 따른다(정책 판정과 로그용).

**보안상 이점.** Recipe는 고정 프로그램이고, LLM 입력은 문자열 변수로만 들어가 제어
흐름을 바꿀 수 없다. LLM이 read-then-send 체인을 새로 만들 수 없으므로, §7이 닫힐
때까지 켤 수 없는 자유형 code_run보다 **먼저 배포할 수 있는 후보**다. 조건은 다음과
같다.

- S0 한도를 적용한다.
- recipe 리뷰 기준에 "슬롯 값이 외부로 나가는 인자에 들어가지 않는가"를 넣는다.
- 쓰기 단계는 위 작성 규칙을 따른다.
- 사람 리뷰를 거치지 않은 공급원은 위 표대로 좁은 표면만 쓴다.

**노출 방식.** 레지스트리는 부팅 후 바뀌지 않으므로, 정적 recipe는 부팅 때 툴로
등록하고, 턴마다 무엇을 보여줄지는 tinicore의 턴별 툴 선택기가 정한다(9절). 나중에 추출된 recipe는
디스패처 하나(`recipe_run(id, slots)`)로 실행한다.

**데이터 위치와 로드 시점.** 제품 recipe는 `argot-host-tv`에 넣어 바이너리와 함께
배포하고, 운영자 recipe는 데이터 루트의 drop-in 디렉터리에 둔다. 모두 부팅 때 한 번
읽는다. 자세한 내용은 8절에 정리했다.

**이름 충돌 주의.** `crates/argot-daemon/src/memory/registry.rs`에 이미 `Recipe`
타입(메모리 scope 조립용)이 있다. 코드에서는 `ToolRecipe`처럼 구분되는 이름을 쓴다.

**Recipe를 어디서 가져오나.** 직접 작성, 강한 LLM으로 오프라인 생성, 실행 기록에서
추출의 세 공급원이 있다. 누가 언제 어떻게 쓰는지는 7절에 정리했다.

**스키마 변경 대응.** 부팅할 때와 MCP 캐시가 갱신될 때 다시 검증한다. 깨진 recipe는
비활성화하고 로그를 남긴다. 부팅은 실패시키지 않는다.

### F. 툴 선택 정확도 (별도 트랙)

admission 표면과 무관하므로 A~E와 병행해서 진행한다. recipe가 실제로 선택되는
흐름은 9절에 정리했다.

> **정정.** 이 항목의 첫 판은 "발화 원문 기반 검색을 새로 만든다"는 전제로 쓰였다.
> 실제로는 tinicore의 턴별 툴 선택기가 이미 발화 원문과 ToolDef `keywords`를
> 대조한다(F14). 그래서 아래 순서로 바꿨다.

1. **기존 선택기에 올라탄다(1차).** recipe의 `examples`에서 `keywords`(정규식)와
   `brief`를 만들어 ToolDef에 싣는다(9.2). 새 검색 엔진 없이, 발화 원문을 기준으로
   LLM 없이 거르는 기존 필터를 그대로 쓴다.
2. **인덱스 쪽을 보강한다(doc2query).** 카탈로그를 캐시할 때 툴·recipe마다
   한국어·영어 예시 발화와 동의어를 한 번 생성해 keywords에 반영한다.
   `gateway_policy.rs:25`의 "동의어 사전은 모델이 더 낫다"는 전제는 경량 모델에서는
   성립하지 않는다.
3. **부족하면 임베딩 선택기를 배선한다(2차).** tinicore에는 tool brief 임베딩으로
   고르는 선택기가 이미 있다(`tini/tinicore/src/tools/selector_graph.rs`,
   `tini/tinicore/src/prompt/context_filter/vector_tool_filter.rs`). argot에서
   on-device embedding provider와 tool-brief 벡터 백엔드를 배선해야 하며, 백엔드를
   argot이 구현해야 하는지는 확인이 필요하다(열린 질문 9). skill 쪽 on-device
   embedding(`tini/tinicore/src/prompt/build.rs:3344`)이 참고가 된다.
4. **BM25F를 새로 만드는 것은 그 뒤에 검토한다.** 1~3으로 recall이 부족할 때만
   한다. 이때 skill, MCP 캐시, recipe를 한 코퍼스로 묶고
   RRF(`tini/tinicore/src/tools/builtins/memory_search.rs:65`의 `rrf_fuse`와 같은
   방식)로 결합한다. 발화는 `TurnContextProvider`로 받을 수 있다
   (`crates/argot-host/src/lib.rs:391`).
5. **최종 선택은 좁혀진 목록에서 LLM이 한다.** function call 자체가 목록 중 하나를
   고르는 객관식이고, recipe를 부르지 않는 것이 "해당 없음"에 해당한다. provider가
   structured output을 지원하면 슬롯 채우기를 제약한다(열린 질문 4).
6. **선택기와 LLM을 따로 측정한다.** 발화에 맞는 recipe가 툴 목록에 들어갔는지
   (선택기 recall)와, LLM이 그중 맞는 것을 골랐는지를 분리한다
   (`dev/inki.dae/tool_search_tool_bench`의 하네스 재사용).

## 7. Recipe 작성 수명주기

런타임의 경량 LLM은 recipe를 쓰지 않는다. 작성은 아래 세 공급원이 맡는다. 이 방식의
핵심이자 대가는 **비용을 런타임 LLM에서 작성 시점(사람이나 강한 LLM)으로 옮기는
것**이다. recipe가 덮는 범위는 작성된 만큼뿐이고, 나머지 요청은 자유형 code_run
(Tier 2)이 계속 맡는다.

| 공급원 | 누가 | 언제 | 신뢰도 | 시작 시점 |
| --- | --- | --- | --- | --- |
| ① 직접 작성 | 제품 개발자, SKILL 작성자 | 개발할 때(빌드 타임) | 가장 높음 | MVP |
| ② 오프라인 생성 | 강한 LLM이 초안, 개발자가 승인 | 개발/CI 시점 | ①과 동일(리뷰 후) | MVP와 병행 |
| ③ 실행 기록에서 추출 | 기기의 데몬이 자동으로 후보 생성 | 런타임(턴 종료 후) | 낮음, 승격 절차 필요 | 계획 문서 §7 해결 후 |

### 7.1 파라미터화의 의미

본문에서 정의 없이 쓰이는 변수가 곧 슬롯이다(D 예시의 `app_name`, `title`).

- **로드할 때**: 본문의 자유 변수 집합이 선언된 슬롯 집합과 일치하는지 검사한다.
  선언되지 않은 자유 변수가 있으면 거부하고, 쓰이지 않는 슬롯은 경고한다.
  tinicore validator는 툴 이름만 보므로(F9), 이 검사는 argot 쪽에서 AST를 순회해
  따로 한다.
- **실행할 때**: 슬롯 값마다 `Stmt::Assign`을 프로그램 앞에 붙여 주입한다(F11).

### 7.2 ① 직접 작성 — MVP의 주 공급원

L0 fast-path의 `fastpath-tool-defs.json`을 관리하는 방식과 같다.

1. **대상 고르기**: 세션 로그에서 툴을 두 번 이상 호출한 턴과 code_run이 실패한
   턴을 모아, 빈도가 높은 다단계 시나리오부터 고른다(7.5).
2. **작성**: flavour 크레이트(`argot-host-tv`)의 데이터 파일에 메타데이터, DSL
   본문, 테스트 케이스를 함께 적는다. 테스트 케이스는 "발화 → 기대 슬롯",
   "stub 툴 응답 → 기대 결과" 형태다.
3. **빌드 타임 검증**: `argot-host-tv`는 tinicore에 의존할 수 없어(CLAUDE.md의
   tinicore-free leaf 규칙) DSL을 직접 파싱하지 못한다. 그래서 검증 테스트는
   daemon과 flavour 양쪽에 의존하는 `crates/argot`(composition root)에 둔다.
   - 실제 `tinicore::ptc_dsl`로 파싱
   - 정적 검사(A)와 7.1의 자유 변수 검사
   - stub 응답으로 실행해 기대값 비교
   - 발화 코퍼스 테스트(`fastpath/corpus_test.rs` 선례)
4. **실기기 확인**: 디바이스 액션 이름이 맞는지는 TV에서만 확인할 수 있다
   (fast-path와 같은 제약).
5. **배포**: 바이너리와 함께 나가고, 부팅할 때와 MCP 캐시가 갱신될 때 다시
   검증한다(8절).

SKILL 작성자도 같은 방식으로 SKILL 폴더에 recipe를 함께 넣을 수 있다. SKILL
본문에 산문으로 적힌 절차를 실행 가능한 형태로 옮기는 것이다. 다만 **런타임에
설치되는 SKILL의 recipe는 빌드 타임 테스트도 사람 리뷰도 거치지 않고** 데몬의 로드
검증만 받는다. 그래서 이 경로의 recipe는 기본적으로 자유형 code_run과 같은
표면(읽기 전용 + gateway)만 쓸 수 있다(D의 공급원별 admission). 운영자가 직접 배치한
recipe(8.1)도 같다.

### 7.3 ② 강한 LLM으로 오프라인 생성 — ①의 작성 비용을 줄이는 도구

- **언제**: `.mcp.json`에 서버를 추가했거나 툴 카탈로그가 바뀌었을 때, 또는 실패
  로그가 쌓였을 때 개발 PC나 CI에서 돌린다. 기기에서는 돌리지 않는다.
- **입력**: 툴 카탈로그(input/outputSchema), 시나리오 발화 예시, recipe 형식 명세와
  예제.
- **출력**: recipe 초안과 테스트 케이스.
- **통과 절차**:
  1. ①과 같은 자동 검증(파싱, 정적 검사, stub dry-run)을 거친다. 읽기 전용 툴이면
     실서버 dry-run도 할 수 있다.
  2. 사람이 보안 기준으로 리뷰한다. 예: 슬롯 값이 외부로 나가는 인자에 들어가지
     않는가, admission 범위를 지키는가, 쓰기 단계가 맨 끝에 한 번만 있는가.
  3. ①과 똑같은 데이터로 커밋한다. 결과물은 ①과 구별되지 않고, 초안을 누가
     썼느냐만 다르다.
- **도구 위치**: `ptc_trust` 선례처럼 `argot-e2e`의 bin이나 `project/scripts/`에
  둔다. 출하 빌드에는 넣지 않는다.

### 7.4 ③ 실행 기록에서 추출 — 나중에

- **전제**: 자유형 code_run이 켜져 있어야 원천 데이터가 생긴다. 계획 문서 §7 때문에
  지금은 켤 수 없으므로 가장 나중이다.
- **방법**:
  1. 성공한 DSL 프로그램의 AST에서, 발화에 나온 리터럴을 슬롯으로 바꾼다.
  2. 툴 사이의 연결은 이미 변수로 표현되어 있어 그대로 보존된다. 발화와 일치하지
     않는 리터럴은 상수로 둔다.
  3. AST 모양이 같은 것끼리 합치고(예시 발화는 누적), 후보로 격리한다. 후보는
     LLM에게 노출하지 않는다.
- **승격**: MVP에서는 자동 승격 없이 N회 성공과 개발자 승인을 요구한다. 성공
  신호가 "사용자가 다시 묻지 않았다" 정도로 약하고, `why_code_run_fail.md`의
  memory poisoning처럼 한 번의 잘못된 관찰이 영구 자산이 될 수 있기 때문이다.
  실패한 턴의 결론은 추출하지 않는다.
- **한계**:
  - 실행 한 번으로는 어떤 리터럴이 슬롯인지 불확실하다.
  - recipe 이름과 설명을 만드는 데 LLM이 필요하다.
  - 예시 발화에 개인정보가 들어가므로 저장 전에 마스킹이 필요하다.

### 7.5 투자 규모를 정하기 전에

세션 로그에서 상위 N개 다단계 시나리오가 전체 다단계 요청의 몇 %를 차지하는지 먼저
측정한다. 이 비율이 낮으면(요청이 롱테일에 흩어져 있으면) recipe보다 Tier 2
가드레일(E, B, A)에 더 투자하는 편이 낫다.

## 8. Recipe 배치와 로드 시점

recipe 파일은 공급원별로 세 곳에 두고, 실행 기록에서 추출한 후보는 별도 위치에 둔다.
argot은 **부팅할 때 한 번** 읽는다. 툴 레지스트리가 부팅 때 만들어지고 이후 바뀌지
않기 때문이다(config에서 `tools.*`가 "재시작 필요" 항목인 것과 같은 이유,
`project/docs/design/daemon/config-hot-reload.md:80`). 예외는 MCP 단계가 들어 있는
recipe의 검증으로, 부팅 때는 할 수 없어 첫 사용 시점으로 미룬다.

### 8.1 위치

| 공급원 | 위치 | 기기에 들어가는 방법 | 따르는 선례 |
| --- | --- | --- | --- |
| 제품 recipe (7.2, 7.3) | `crates/argot-host-tv/src/recipes/` — `include_str!`로 바이너리에 포함 | RPM/TPK와 함께 배포 | `fastpath-tool-defs.json` (`crates/argot-host-tv/src/fastpath/mod.rs:142`) |
| 운영자 recipe | `<data_root>/recipes/` — Tizen은 `/opt/usr/share/argot/recipes/`, 호스트는 `~/.argot/recipes/` | 파일 복사 후 서비스 재시작 | `signals/`, `subagents/` drop-in 디렉터리 (`crates/argot-config/src/lib.rs:1659,1667`) |
| SKILL 동봉 recipe (선택) | `<data_root>/skills/<skill>/recipes/` | 스킬 설치와 함께 | `skills_dir` (`lib.rs:1651`) |
| 추출 후보 (7.4) | `<data_root>/state/recipes/candidates/` | 데몬이 기록한다. 승격할 때 사람이 위 두 위치 중 하나로 옮긴다 | `state/`는 데몬이 쓰는 런타임 상태 영역 (`state_dir`, `lib.rs:1594`) |

- **운영자 recipe를 데이터 루트에 두는 이유**: Tizen의 `/usr`는 읽기 전용이다.
  `signals_dir`의 주석도 "쓰기 가능한 데이터 루트에 둬서 `/usr` 패키징 없이 추가할
  수 있게 한다"는 이유를 적고 있다. `argot-config`의 `Paths`에 같은 형태의
  `recipes_dir()`를 추가한다.
- **제품 recipe가 전달되는 경로**: fast-path와 똑같다. 그래서 argot-daemon은 flavour
  크레이트에 의존하지 않는다.
  1. `argot_host_tv::recipe_defs()`
  2. `crates/argot/src/flavour.rs`
  3. `ProductDefinition::with_recipe_defs(Value)` — `with_fastpath_defs`
     (`crates/argot-host/src/lib.rs:867`)와 같은 형태로 새로 추가하고, 계약 쪽은
     내용을 해석하지 않는다.
  4. 데몬의 `into_parts()`
- **이름 충돌**: `expose_as` 이름이 기존 툴과 겹치면 거부한다. 같은 `id`가 제품과
  운영자 양쪽에 있을 때의 처리는 열린 질문 7.

### 8.2 로드 시점 (부팅 순서 기준)

1. **컴파일할 때**: 제품 recipe 파일이 바이너리에 포함된다. 파싱은 아직 하지 않는다.
2. **부팅, `definition.into_parts()`** (`crates/argot-daemon/src/boot/mod.rs:351`):
   제품 recipe 데이터를 받는다.
3. **부팅, `build_tool_registry`** (`crates/argot-daemon/src/boot/runtime.rs:452`):
   레지스트리를 `Arc`로 고정하기 직전에 다음을 한다.
   - 세 위치의 파일을 모두 읽고 파싱한다. DSL 본문, 슬롯 스키마, 자유 변수
     검사(7.1)가 여기서 이뤄진다.
   - 로컬 툴 단계는 이미 등록된 툴 정의와 대조해 검증한다.
   - 통과한 recipe를 가상 툴로 등록한다.
   - 실패한 recipe는 건너뛰고 로그만 남긴다. 부팅은 실패시키지 않는다.
   - 전제 조건: code_run처럼 두 겹의 게이트가 모두 켜져 있어야 한다. DSL 엔진이
     `ptc-dsl` feature 뒤에 있으므로 그 feature가 컴파일되어 있어야 하고, config
     게이트(예: `[tools.recipe] enabled`, 기본 OFF)도 켜져 있어야 한다.
4. **첫 사용 때 (MCP 단계가 있는 recipe만)**
   - 부팅은 MCP 서버에 접속하지 않는다. `tools/list`는 첫 gateway 호출 때 가져온다
     (`crates/argot-daemon/src/mcp/mod.rs:200-204`). 그래서 부팅 시점에는 MCP 스키마가
     없다.
   - 첫 호출 때 캐시를 채우고 검증한다. 실패하면 태그된 오류로 끝내고 이후
     비활성화한다.
   - 선택 사항으로, 부팅 뒤 백그라운드에서 `prefetch_all`
     (`tini/tinicore/src/mcp/bridge.rs:2040`)로 미리 검증할 수도 있다. 부팅을 막지
     않는다는 원칙은 지켜진다.
5. **MCP 캐시가 갱신될 때**: 다시 검증한다.
6. **실행할 때마다**: 파일을 다시 읽지 않는다. 슬롯을 주입하고 실행만 한다.

### 8.3 추가하거나 고치면

- **재시작해야 반영된다.** signals와 subagents도 "부팅 때 한 번 로드"이고, 그와 같다.
- **재시작 없이 반영하려면**, 개별 툴로 등록하지 않고 단일 `recipe_run` 디스패처로
  노출하면 된다. 레지스트리를 건드리지 않고 recipe 목록만 다시 읽을 수 있다(열린
  질문 6).

### 8.4 파일 형식

JSON(fast-path 선례)과 YAML 중에서 고른다. 어느 쪽이든 DSL 본문을 문자열 필드에
넣으면 줄바꿈 이스케이프가 불편하므로, 메타데이터와 본문을 두 파일로 나누는 방식도
고려한다(열린 질문 8).

## 9. Recipe 선택 흐름

### 9.1 LLM에 전달되는 것과 시점

- **LLM에 가는 것은 recipe의 툴 정의뿐이다.** 이름, 설명, 슬롯 스키마만 가고, DSL
  본문은 LLM에 가지 않는다.
- **전달 시점은 LLM 요청을 만들 때다.** tinicore가 그 턴에 보낼 툴 목록을 고르고
  (F14), 여기에 뽑힌 recipe 툴 정의가 요청의 `tools` 배열에 들어간다. 뽑히지 않은
  recipe는 discoverable로 남아 `tool_search`로 불러올 수 있다.
- 1절에서 문제로 든 "LLM이 키워드를 뽑아 검색"하는 과정은 이 다음 단계인 MCP
  gateway의 `query`다. recipe는 이 단계를 거치지 않는다.

### 9.2 recipe를 ToolDef로 바꾸는 규칙

로더(8.2)가 recipe를 다음과 같이 ToolDef로 바꿔 등록한다.

| recipe 필드 | ToolDef 필드 | 역할 |
| --- | --- | --- |
| `expose_as` | `name` | function call 이름 |
| `description` | `description` | LLM이 고를 때 읽는 설명. 예시 1~2개를 넣는다(예제가 그대로 복사되는 성질을 이용, 3.1) |
| `examples` → 정규식 | `keywords` | 선택기가 발화와 대조한다. **뽑힐지 말지(recall)가 여기서 정해진다** |
| `examples` 요약 | `brief` | 툴 단위 관련성 판단에 쓰인다 |
| `slots` | `parameters` | LLM이 채울 빈칸 |
| — | `namespace`, `namespace_tier` | 항상 노출할지 여부 |
| `body` | (전달 안 함) | 데몬 내부에서만 쓴다 |

- **등급(tier)**: Core나 UserDefined로 두면 매 턴 항상 전달되어 토큰이 낭비된다.
  Device 등급으로 두고 keywords가 맞을 때만 전달되게 한다.
- **namespace 크기**: 선택기는 namespace 단위로 활성화하므로, 모든 recipe를
  `recipe` 하나에 넣으면 키워드 하나만 맞아도 전부 딸려 들어간다. recipe별로 두거나
  작은 도메인 단위로 나눈다.

### 9.3 한 턴의 흐름

```
사용자 발화
 │
 ├─ (0) L0 fast-path [tinicore, LLM 없음]
 │     frame이 발화 전체와 맞으면 슬롯을 추출해 recipe 툴을 직접 호출 → 템플릿 응답
 │     맞지 않거나 모호하면 → 아래 LLM 턴으로
 │
 ├─ (1) 이번 턴 툴 목록 선정 [tinicore 선택기, LLM 없음]
 │     발화 ↔ recipe keywords → 맞은 recipe의 툴 정의만 목록에 포함
 │
 ├─ (2) LLM 호출 [경량 LLM]
 │     목록에서 recipe 하나를 function call로 선택 + 슬롯을 발화 표현 그대로 채움
 │
 ├─ (3) recipe 실행 [argot, 결정론적]               (10절)
 │     슬롯 검증 → 발화 대조 → 별칭 적용 → DSL 본문 실행 → 결과 문장
 │
 └─ (4) 응답: LLM이 결과 문장을 사용자에게 전달 (fast-path 경로만 LLM 없이 응답)
```

### 9.4 L0 fast-path로 부를 수 있는 recipe

(0)에는 두 가지 제약이 있다(F15).

- **슬롯 타입이 제한된다.** fast-path 추출기는 percent, duration, clocktime, bool만
  지원한다. 앱 이름이나 콘텐츠 제목 같은 자유 텍스트 슬롯은 추출할 수 없어서, 그런
  recipe는 (1)~(2)의 LLM 경로를 탄다. fast-path로 부를 수 있는 것은 "30분 뒤에
  꺼줘"처럼 시간·숫자·켜고 끄기 슬롯만 있거나 슬롯이 없는 recipe다.
- **호출 조건**: frame이 가리키는 툴은 main surface에 있어야 하고 승인이 필요 없어야
  한다. recipe 툴도 이 조건을 만족해야 한다. frame은 툴을 한 번만 호출하지만,
  recipe는 그 한 번 안에서 여러 툴을 실행하므로 문제없다.

### 9.5 LLM이 잘못 고를 때

- **recipe 대신 다른 툴이나 자유형 code_run을 부르면** 기존 경로(Tier 2)로 정상
  진행된다. recipe는 선택지 중 하나일 뿐이다.
- **엉뚱한 recipe를 고르면** 대부분 태그된 실패로 걸린다. 슬롯 값이 발화에 없거나,
  resolver가 대상을 찾지 못하는 경우다. 그러면 LLM이 다시 고른다.
- **발화도 맞고 슬롯도 맞는데 의도만 다른 오선택은 막을 수 없다.** recipe의
  description·keywords 품질과 선택 정확도 측정(14절)으로 관리한다.
- **목록에 없으면** `tool_search`로 찾을 수 있지만, 이 경로는 LLM이 검색어를 써야
  해서 경량 모델에서는 약하다. keywords가 recall을 책임져야 하는 이유다.

## 10. Recipe 실행 과정

LLM이 recipe 툴을 function call로 부른 순간부터 결과가 LLM에 돌아가기까지의
과정이다. 예시는 D의 recipe와 "넷플릭스에서 오징어게임 틀어줘"라는 발화다.

### 10.1 진입: orchestrator를 거쳐 recipe 툴로

LLM이 `play_content({"app_name":"넷플릭스","title":"오징어게임"})`를 호출하면,
tinicore orchestrator가 이 호출을 다른 툴과 똑같이 처리한다.

- **슬롯 스키마 검증은 여기서 이미 일어난다(F16).** 인자를 ToolDef의
  `parameters`(= 슬롯 스키마)로 검증하므로, 타입·필수 값·enum·모르는 키 위반은
  recipe 코드가 실행되기 전에 태그된 실패로 LLM에 돌아간다.
- **승인 정책, hook, quota, 결과 크기 제한도 이 호출 한 건에 적용된다.** code_run
  내부의 개별 호출이 orchestrator를 우회하는 것과 다르다.
- recipe ToolDef의 정책 필드는 로더가 정한다(D). `approval_mode`는 `Never`,
  `action_type`은 본문 단계 중 가장 강한 것(모두 읽기면 `Read`),
  `timeout_override_secs`는 code_run처럼 실행 마감 시간에 여유분을 더한 값이다.

이후 recipe 툴의 `RustTool::execute(args, ctx)`가 호출된다.

### 10.2 슬롯 후처리 (인터프리터를 시작하기 전)

1. **정규화**: 공백과 유니코드 표기를 정리한다. 숫자형 슬롯은 tinicore의 공개
   추출기(F17)를 재사용해 "삼십"을 30으로 바꾼다. 변환에 실패하면 태그된 실패로
   끝낸다.
2. **발화 대조(grounding)**: `grounded` 슬롯 값은 정규화한 발화 안에 포함되어 있어야
   한다. 발화는 `ctx.current_user_message`로 읽는다(F17). "넷플릭스에서"처럼 조사가
   붙어도 부분 문자열로 포함되므로 통과한다. 발화에 없는 값이면 LLM이 지어낸 값으로
   보고 태그된 실패로 돌려보낸다. **툴을 하나도 부르기 전에** 걸러진다.
3. **별칭 적용**: 발화 대조를 통과한 원래 표현을 슬롯의 `aliases` 표로 표준 표기로
   바꾼다("넷플릭스" → "Netflix"). 표에 없으면 그대로 두고 뒤의 resolver가 판단한다.
   대조는 반드시 별칭을 적용하기 **전** 표현으로 한다 — 표준 표기는 발화에 없기
   때문이다.

### 10.3 프로그램 준비

- 파싱과 검증은 로드할 때 끝나 있다(8.2). 호출마다 드는 비용은 캐시된 AST를
  복제하고, 슬롯마다 `Stmt::Assign` 노드를 앞에 붙이는 것뿐이다(F11).
  ```
  app_name = "Netflix"       ← 문자열 리터럴 노드로 주입 (코드로 해석될 여지 없음)
  title = "오징어게임"
  apps = app_list()          ← 여기부터 사전 작성된 본문
  ...
  ```
- **이 recipe가 부를 수 있는 툴은 AST에서 정적으로 정해진다.** validator는 호출
  대상이 변수가 아니라 이름일 때만 통과시키므로(`ptc_dsl/validator.rs`의 호출 형태
  규칙), 로더는 본문에 등장하는 툴 이름만 허용하는 recipe 전용 executor(가칭
  `RecipeSurface`)를 만든다. 슬롯 값이 무엇이든 다른 툴에는 닿을 수 없다.
- `RecipeSurface`는 C의 `DslSurface`와 같은 방식(가상 정의 노출, MCP 호출 번역,
  `util.*` 처리)을 쓴다. 차이는 허용 범위다. 안쪽 executor는 공급원에 따라 정해진다:
  제품 recipe는 `RecipeAdmittedExecutor`, 운영자·SKILL recipe는 `AdmittedExecutor`다
  (D). 그 위에서 이 recipe의 툴 목록으로 한 번 더 좁힌다.

### 10.4 실행

인터프리터는 `spawn_blocking` 스레드에서 돌고, S0 한도(`with_max_steps`,
`with_max_tool_calls`, sink의 마감 시간 검사)를 건다. DSL 안의 툴 호출 한 건은 다음
경로를 지난다.

```
hits = content_search(app_id=app_id, query=title)
  → ChannelSink::call  (blocking 스레드)            sink.rs:83   마감·호출 수 검사
  → mpsc 채널 → serve_tool_calls  (async)
  → dispatch → dispatch_script_tool_call            sink.rs:157
       ├ 중첩 깊이 상한, 재진입 denylist
       ├ 인자 스키마 검증 → E_INVALID_ARGS   (A의 수리는 이 직전)
       └ executor.execute(name, args)
  → RecipeSurface  (이 recipe의 툴 목록만 허용)
       ├ 로컬 툴           → 안쪽 executor
       ├ "<server>.<tool>" → mcp_<server>_search(action="call") 번역   (C)
       └ util.*            → 프로세스 안에서 처리
  → 결과 정규화 (B): isError → 실패, structuredContent → 값 …
  → DSL 값으로 변환 → 인터프리터로 반환
```

- 순차 실행이다. DSL은 단일 스레드다.
- **resolver(`util.pick`)**: 목록에서 기준을 넘는 유일한 최적 후보를 고른다. 여럿이면
  `E_AMBIGUOUS`, 없으면 `E_NO_MATCH`로 끝난다. 표기 체계 차이는 10.2의 별칭 표나
  목록의 현지화된 이름 필드로 해결한다.
- **첫 실패에서 전체가 중단된다**(try/except 없음). 실패는 태그를 달고 올라온다:
  gate의 `E_*`, resolver의 `E_AMBIGUOUS`/`E_NO_MATCH`, 한도의 `DEADLINE`/`CALL_LIMIT`,
  인터프리터의 `RUNTIME_ERROR`.
- **앞서 실행된 단계는 되돌리지 않는다.** 그래서 D의 작성 규칙("쓰기는 맨 끝에 한
  번")을 둔다.

### 10.5 결과 만들기

- **성공**: 본문의 `emit`이 결과 문장이나 값을 만든다(DSL의 문자열 `+`로 문장을 조립
  할 수 있다). 이를 JSON으로 바꿔 `ToolResult::ok`로 돌려준다. `data`에는 recipe id,
  툴 호출 수, 적용한 수리, 단계별 소요 시간을 담아 측정(14절)에 쓴다. code_run의
  결과 형태와 같다.
- **실패**: 태그에 맞는 `on_error` 템플릿으로 문장을 만들어 태그와 함께
  `ToolResult::err`로 돌려준다. 템플릿이 없는 태그는 일반 메시지를 쓴다.
- **결과 크기 제한**은 orchestrator가 recipe 호출 결과에 적용한다.
- **로그**: recipe id, 단계별 툴 이름·소요 시간·결과, 최종 태그를 남긴다. 슬롯 값은
  개인정보일 수 있으므로 마스킹한다.

### 10.6 응답과 LLM 호출 수

tinicore에는 **툴 결과만으로 턴을 끝내는 장치가 없다(F18).** 그래서 LLM 경로에서는
recipe 결과가 나온 뒤 agent loop이 LLM을 한 번 더 부른다.

- 결과 문장과 `on_error` 템플릿은 recipe의 출력을 미리 만들어 두는 역할이다. 마지막
  LLM 호출은 그 문장을 사용자에게 전달하는 쉬운 일만 하므로, 경량 모델에게도 부담이
  적다.
- LLM 없이 끝나는 것은 fast-path 경로(9.4)뿐이다. fast-path는 tinicore가 템플릿으로
  직접 응답을 만든다.
- 턴당 LLM 호출 수는 recipe 경로가 2회(선택·슬롯 채우기, 결과 전달), 자유형
  code_run이 2회 이상(프로그램 작성, 재시도, 요약), ReAct가 툴 N개일 때 N+1회다.
- 마지막 호출까지 없애려면 tinicore에 "이 툴 결과로 턴을 끝낸다"는 기능이
  필요하다(열린 질문 10).

### 10.7 예시로 따라가기

| 단계 | 일어나는 일 |
| --- | --- |
| 10.1 | orchestrator가 `{"app_name":"넷플릭스","title":"오징어게임"}`를 슬롯 스키마로 검증 → 통과 |
| 10.2 | "넷플릭스"와 "오징어게임"이 모두 발화에 있음 → 통과. 별칭 표로 "넷플릭스" → "Netflix" |
| 10.3 | `app_name = "Netflix"`, `title = "오징어게임"`을 AST 앞에 붙임 |
| 10.4 | `app_list()` → `util.pick` → `app_id` → `content_search(...)` → `util.first` → `content_play(...)` (쓰기는 마지막 1회) |
| 10.5 | `emit("재생을 시작했어요: " + first.title)` → `ToolResult::ok` |
| 10.6 | LLM이 그 문장을 사용자에게 전달 |

앱 이름이 여러 앱과 맞으면 10.4에서 `E_AMBIGUOUS`로 끝나고, 템플릿 질문("어느 앱을
말씀하시는 건가요? …")이 LLM을 거쳐 사용자에게 간다. 사용자가 답하면 다음 턴에 LLM이
더 구체적인 슬롯으로 recipe를 다시 부른다.

## 11. 리뷰 반영 내역

### 11.1 2차 리뷰 (7~10절 추가 후)

| 심각도 | 지적 | 반영 |
| --- | --- | --- |
| HIGH | `RecipeSurface`의 안쪽 executor가 정의되지 않았다. `AdmittedExecutor`를 그대로 쓰면 D 예시의 쓰기 단계(`content_play`)가 실패한다 | D에 공급원별 admission 표와 `RecipeAdmittedExecutor` 판정 기준을 명시했다. 리뷰가 제안한 기준("`Required` 계열 제외")은 `Auto`+쓰기가 승인을 묻는다는 점(F19)을 반영해 보완했고, argot 정책상 승인 없이 도는 `bash_run`(F20)은 명령 주입 위험 때문에 따로 뺐다. recipe 툴 자신의 `approval_mode`(= `Never`)도 명시했다. |
| HIGH | 사람 리뷰가 없는 SKILL recipe에 "1.0 동등성"을 기본값으로 주면 D의 보안 논거가 깨진다 | 운영자·SKILL recipe는 기본적으로 자유형 code_run과 같은 좁은 표면만 쓴다. "1.0 동등성"은 빌드 타임 리뷰를 거친 제품 recipe에만 준다. |
| MEDIUM | "쓰기는 맨 끝에 한 번" 검사가 표현식 안(다른 호출의 인자 등)까지 들어가는지 불명확하다 | validator의 `check_expr`와 같은 재귀 구조로 평가 순서대로 훑는다고 명시하고, 거부·허용 테스트 케이스를 적었다. |

### 11.2 1차 리뷰

| 심각도 | 지적 | 반영 |
| --- | --- | --- |
| CRITICAL | A의 enum 근사 매칭과 근사 키 치환이 태그된 실패를 조용한 오답으로 바꿀 수 있다 | A를 값의 의미를 바꾸지 않는 수리로 축소하고 수리 기록을 남긴다. 같은 원칙을 resolver에도 적용한다(D). |
| CRITICAL | C와 D가 별도 카탈로그로 validator=executor 단일 기준을 깬다 | code_run 전용 `DslSurface`로 재설계. 공유 `AdmittedExecutor` 확장은 F10 때문에 기각. |
| HIGH | `tools_for_server`를 code_run 경로에서 부를 수 없다(bridge 타입 소거) | 소거 전 핸들을 보관하고 code_run 도구가 소유한다. §7 MEDIUM과 함께 처리. |
| HIGH | `with_max_steps` 미설정. recipe도 같은 취약점을 물려받는다 | S0을 모든 단계의 선결 조건으로 둔다. |
| MEDIUM | MCP `isError`를 아무 곳에서도 실패로 처리하지 않는다 | B에 포함하고 1단계로 앞당긴다. |
| MEDIUM | `util.*`를 sink에서 가로채기만 하면 validator 단계에서 이미 거부된다 | `DslSurface`의 가상 정의로 노출한다. |
| MEDIUM | 단항 `-` 설명 오류는 실제 버그다 | E에 포함. |
| LOW | D의 "제어 흐름을 못 바꾼다"는 주장은 타당하다. F는 큰 별도 서브시스템이다 | F를 별도 트랙으로 분리. |

## 12. 기각하거나 보류한 대안

- **YAML 선언형 step 엔진을 따로 만드는 안**: 기각. DSL 파이프라인(parse →
  validate → gate → admission)을 재사용하는 편이 작고, 검증 경로도 공유된다.
- **공유 `AdmittedExecutor`에 가상 툴을 직접 추가하는 안**: 기각. JS skill과 search
  engine 같은 다른 재진입 표면에 노출된다(F10).
- **enum 근사 매칭 등 값의 의미를 바꾸는 자동 수리**: 기각(3.1의 원칙).
- **동의어 지식을 런타임 LLM에 맡기는 현재 전제**: 경량 모델에서는 기각하고,
  인덱스 쪽 보강(F)으로 옮긴다.
- **LLM이 JSON 실행 계획을 쓰고 정적으로 검증하는 안**: 보류. 결국 조합을 LLM이
  하게 되므로, recipe가 덮지 못하는 롱테일에서 자유형 DSL과 비교해 필요할 때
  검토한다.

## 13. 단계별 순서

| 단계 | 내용 | tini 수정 | 비고 |
| --- | --- | --- | --- |
| 0 | S0: 실행 한도 | 공개 API 설정은 불필요. 값 크기 상한과 취소는 논의 필요 | 모든 단계의 전제 |
| 1 | E + B + A(로컬 툴 정적 검사, 값을 바꾸지 않는 수리) | 불필요 | 파라미터 오류를 직접 겨냥 |
| 2 | C: `DslSurface`, bridge 핸들 소유, 읽기 전용 allowlist | 불필요 | §7 CRITICAL 결정과 함께. MCP 인자 검증이 gate로 자동 적용됨 |
| 3 | D: Recipe MVP — 로더(8절), `RecipeAdmittedExecutor`(D), ① 직접 작성으로 핵심 시나리오 5~10개, ② 생성 도구 병행 (7절) | 불필요(`util.*`를 upstream builtin으로 가면 필요) | 착수 전 7.5 측정. 자유형 code_run보다 먼저 켤 수 있는 경로 |
| 4 | ③ 실행 기록에서 추출 (7.4) | 불필요 | 자유형 code_run 활성화 후. 격리·승격 절차 포함 |
| 병행 | F: 선택 정확도 — keywords 품질 → (부족하면) 임베딩 선택기 배선 → (그래도 부족하면) BM25F | 불필요 | 별도 트랙 (9절) |

## 14. 측정 계획

- 착수 전: 상위 N개 다단계 시나리오가 다단계 요청 전체에서 차지하는 비율(7.5).
- `ptc_trust` 방식으로 세 가지를 비교한다: ReAct(baseline), 자유형 code_run, recipe.
- 지표: 정답률, **태그 없는 오답(`WRONG`) 수는 따로**, 태그된 실패와 재시도 수, LLM
  호출 수, 토큰, 툴 호출 수, 적용된 수리 수.
- 선택 정확도: 선택기 recall(발화에 맞는 recipe가 툴 목록에 들어갔는가), LLM 선택
  정확도(목록 중 맞는 recipe를 골랐는가), 부르지 말아야 할 때 부르지 않았는가.
- 궤적 검증: 답이 맞아도 경로가 다르면(예: ID 하드코딩) 따로 센다
  (`ptc_live` 방식).
- 수치는 모델 버전과 함께 만료된다. 모델을 바꾸면 다시 측정한다.

## 15. 열린 질문

1. **Recipe admission 확장 여부**: 기본값은 정했다(D) — 제품 recipe는 "1.0 동등성",
   운영자·SKILL recipe는 자유형 code_run과 같은 좁은 표면이다. 남은 결정은 두 가지다.
   (a) 운영자 recipe가 config로 "1.0 동등성"을 명시적으로 켤 수 있게 할지.
   (b) `RecipeAdmittedExecutor`의 제외 목록(셸 실행, egress, 헤드리스 금지, 재진입)이
   충분한지 — 예를 들어 승인 없이 도는 다른 제품 툴 중 문자열 인자를 해석하는 것이
   있는지.
2. **`util.*` 헬퍼**: code_run 표면의 가상 툴(argot)로 할지, upstream builtin(tini)으로
   할지. 툴 호출 예산을 쓸지 여부.
3. **§7 CRITICAL 대응 방향**: code_run에서 `action="call"`을 전면 금지할지, 툴 단위
   allowlist(C)로 갈지. `file_read` 경로 봉쇄를 broker 배선으로 할지 경로 접두사
   거부로 할지.
4. **structured output 지원**: 경량 LLM과 provider가 출력 제약(grammar/JSON schema)을
   지원하는지. 슬롯 채우기와 객관식 선택의 신뢰도에 직결된다.
5. **Recipe MVP 대상**: TV 제어 시나리오와 MCP 조회 시나리오 중 어느 것부터 할지.
6. **Recipe 노출 방식**: 부팅 때 개별 툴로 등록할지, 단일 `recipe_run` 디스패처로
   할지. 툴 정의 토큰과 선택 정확도 사이의 절충이며, 재시작 없이 recipe를 반영할 수
   있는지도 이 선택에 달려 있다(8.3).
7. **같은 `id`의 충돌 처리**: 제품 recipe를 우선하고 운영자 쪽은 경고와 함께
   거부하는 것을 제안한다. 제품 recipe는 리뷰를 거쳤기 때문이다. 핫픽스용으로
   명시적 override를 허용할지는 결정이 필요하다.
8. **파일 형식**: JSON(fast-path 선례, 의존성 추가 없음), YAML(읽기 쉽고 워크스페이스에
   이미 `serde_yaml`이 있음), 또는 메타데이터(`<id>.recipe.json`)와 DSL
   본문(`<id>.dsl`)을 나눈 두 파일 중에서 고른다.
9. **임베딩 선택기 배선**: keywords만으로 선택기 recall이 부족할 때 tinicore의 임베딩
   기반 선택기를 배선할지. 그 경우 on-device embedding provider와 tool-brief 벡터
   백엔드를 argot이 구현해야 하는지 확인이 필요하다.
10. **툴 결과로 턴 종료**: recipe 경로의 마지막 LLM 호출(결과 전달)까지 없애려면
    tinicore에 "이 툴 결과로 턴을 끝낸다"는 기능이 필요하다(F18, 10.6). upstream에
    제안할지.
