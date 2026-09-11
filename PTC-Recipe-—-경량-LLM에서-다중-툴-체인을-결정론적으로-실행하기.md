# PTC Recipe — 경량 LLM에서 다중 툴 체인을 결정론적으로 실행하기

- 작성일: 2026-09-11
- 기준 브랜치: `dev/inki.dae/code_run_ptc_dsl` (`c86336b3`)
- 상태: **설계 제안 (미구현)** — code-reviewer 리뷰 반영본
- 관련 문서:
  [`plan/2026-09-09-code-run-dsl-backend.md`](plan/2026-09-09-code-run-dsl-backend.md)
  (DSL 백엔드 구현 계획, §7 보안 후속),
  [`code_run_tools_policy.md`](code_run_tools_policy.md) (admission 정책 근거)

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
| 반복·분기·실패 처리 | LLM이 DSL로 작성 | 실행기와 템플릿 응답 (코드) |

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

## 5. 전체 구조

```
발화 ─┬─ Tier 0: L0 fast-path (기존, 단일 툴, LLM 없음)
      ├─ Tier 1: Recipe (신규, 핵심)
      │    ① 발화 기반 검색으로 recipe 후보 top-k            (F)
      │    ② LLM: 후보 중 하나 선택(또는 none) + 슬롯 채우기
      │    ③ 코드: 슬롯 스키마 검증, 발화 대조, resolver로 ID 해석
      │    ④ 사전 작성된 DSL 본문을 결정론적으로 실행          (D)
      │    ⑤ 템플릿 응답, 또는 LLM이 한 번 요약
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
유지되고, 다른 재진입 표면에는 영향이 없다.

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
examples:                        # 검색 인덱스용 (F)
  - 넷플릭스에서 오징어게임 틀어줘
  - play Stranger Things on Netflix
slots:
  app_name: { type: string, grounded: true }   # 발화에 있는 표현 그대로
  title:    { type: string, grounded: true }
on_error:
  E_NO_MATCH:  "'{{app_name}}' 앱을 찾지 못했어요"
  E_AMBIGUOUS: "어느 앱을 말씀하시는 건가요? {{candidates}}"
body: |
  apps = app_list()
  app_id = util.pick(items=apps.apps, field="name", like=app_name, take="id")
  hits = content_search(app_id=app_id, query=title)
  first = util.first(list=hits.items)
  emit(content_play(content_id=first.id))
```

**실행 과정**

1. 로드할 때 본문을 파싱하고 `DslSurface` 기준으로 정적 검증한다(A의 검사 포함).
2. 호출될 때 슬롯을 JSON 스키마로 검증한다.
3. 발화 대조: `grounded` 슬롯 값은 정규화한 발화에 포함되어야 한다. 아니면
   거부하거나 되묻는다. 숫자 표기 정규화("삼십"→30)는 코드가 한다.
4. 슬롯마다 `Stmt::Assign` 노드를 프로그램 앞에 붙인다(F11). 소스 문자열을 이어
   붙이는 방식과 달리 이스케이프나 주입 문제가 없다.
5. S0 한도를 건 인터프리터로 실행한다.
6. 실패 태그를 `on_error` 템플릿에 연결해, LLM을 다시 부르지 않고 응답한다.

**`util.*` 헬퍼** (`first`, `len`, `pick` 등)는 `DslSurface`의 가상 정의로 노출하고
프로세스 안에서 처리한다. 다른 방법은 `split`처럼 upstream builtin으로 올리는
것이다(열린 질문 2).

**resolver(`util.pick`)에도 A의 원칙을 적용한다.** 사용자 표현을 식별자로 바꾸는
fuzzy 매칭은 그 자체로 "값을 고르는" 행위다. 기준을 넘는 **유일한 최적 후보**가
있을 때만 해석하고, 후보가 여럿이면 `E_AMBIGUOUS`, 없으면 `E_NO_MATCH`로 끝낸다.
절대 추측하지 않는다.

**admission — "1.0 동등성" 불변식.** Recipe의 모든 단계는 메인 루프에서 **승인
프롬프트 없이 실행되는 툴**만 쓸 수 있다: 읽기 전용 툴, autoApprove MCP 툴, 그리고
fast-path가 직접 디스패치할 수 있는 수준의 승인 불필요 제품 툴. 승인이 필요한 툴은
로드 단계에서 정적으로 거부한다. 신뢰가 새로 늘어나지 않으므로 autoApprove 서버를
허용한 근거와 같다. 자유형 code_run의 표면(읽기 전용 + gateway)보다 넓으므로 별도
결정이 필요하다(열린 질문 1).

**보안상 이점.** Recipe는 리뷰를 거친 고정 프로그램이고, LLM 입력은 문자열 변수로만
들어가 제어 흐름을 바꿀 수 없다. LLM이 read-then-send 체인을 새로 만들 수 없으므로,
§7이 닫힐 때까지 켤 수 없는 자유형 code_run보다 **먼저 배포할 수 있는 후보**다.
조건은 다음과 같다.

- S0 한도를 적용한다.
- recipe 리뷰 기준에 "슬롯 값이 외부로 나가는 인자에 들어가지 않는가"를 넣는다.

**노출 방식.** 레지스트리는 부팅 후 바뀌지 않으므로, 정적 recipe는 부팅 때 툴로
등록하고 턴마다 무엇을 보여줄지는 F의 선택 경로에 맡긴다. 나중에 추출된 recipe는
디스패처 하나(`recipe_run(id, slots)`)로 실행한다.

**데이터 위치.** TV recipe는 `argot-host-tv`의 데이터 파일로 두고,
`ProductDefinition::with_fastpath_defs`(`crates/argot-host/src/lib.rs:863`)와 같은
형태로 계약에 실어 넘긴다. 계약 쪽은 내용을 해석하지 않는다. 범용·MCP recipe는
운영자 디렉터리나 SKILL 폴더에 함께 둔다.

**이름 충돌 주의.** `crates/argot-daemon/src/memory/registry.rs`에 이미 `Recipe`
타입(메모리 scope 조립용)이 있다. 코드에서는 `ToolRecipe`처럼 구분되는 이름을 쓴다.

**Recipe를 어디서 가져오나**

1. **직접 작성**: SKILL 본문에 산문으로 적힌 다단계 절차를 recipe로 옮긴다. 빈도가
   높은 시나리오부터 시작한다.
2. **강한 LLM으로 오프라인 생성**: 캐시된 툴 카탈로그로 초안을 만들고, 정적 검증,
   dry-run, 사람 리뷰를 거쳐 데이터로 배포한다. 경량 모델은 런타임에 코드를 쓰지
   않는다.
3. **성공한 DSL 실행에서 추출**: 발화에 나온 리터럴을 슬롯 파라미터로 바꾸면
   후보가 된다. 후보는 격리해 두고 N회 성공한 뒤에만 승격한다. 실패한 턴의 결론은
   추출하지 않는다(`why_code_run_fail.md`의 memory poisoning 교훈).

**스키마 변경 대응.** 부팅할 때와 MCP 캐시가 갱신될 때 다시 검증한다. 깨진 recipe는
비활성화하고 로그를 남긴다. 부팅은 실패시키지 않는다.

### F. 툴 선택 정확도 (별도 트랙)

A~E보다 훨씬 큰 새 서브시스템이다. admission 표면과 무관하므로 병행해서 진행한다.

- **발화 원문으로 검색한다.** `TurnContextProvider`는 `TurnInput::text()`로 발화를
  받는다(`crates/argot-host/src/lib.rs:387`). LLM 키워드는 보조 신호로만 쓴다.
- **하나의 코퍼스로 묶는다.** skill, MCP 캐시, recipe를 합쳐 BM25F(이름 > 예시 >
  설명)와 기존 on-device skill embedding(`tini/tinicore/src/prompt/build.rs:3344`)을
  RRF로 결합한다(`tini/tinicore/src/tools/builtins/memory_search.rs:65`의
  `rrf_fuse`와 같은 방식).
- **인덱스 쪽을 보강한다(doc2query).** 카탈로그를 캐시할 때 툴·recipe마다
  한국어·영어 예시 발화와 동의어를 한 번 생성해 둔다. `gateway_policy.rs:25`의
  "동의어 사전은 모델이 더 낫다"는 전제는 경량 모델에서는 성립하지 않는다.
- **최종 선택은 객관식으로 한다.** top-k 중 ID 하나 또는 none을 고르게 하고,
  provider가 지원하면 structured output으로 제약한다.
- **검색과 선택을 따로 측정한다.** 검색 recall@k와 LLM 선택 정확도를 분리한다
  (`dev/inki.dae/tool_search_tool_bench`의 하네스 재사용).

## 7. 리뷰 반영 내역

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

## 8. 기각하거나 보류한 대안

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

## 9. 단계별 순서

| 단계 | 내용 | tini 수정 | 비고 |
| --- | --- | --- | --- |
| 0 | S0: 실행 한도 | 공개 API 설정은 불필요. 값 크기 상한과 취소는 논의 필요 | 모든 단계의 전제 |
| 1 | E + B + A(로컬 툴 정적 검사, 값을 바꾸지 않는 수리) | 불필요 | 파라미터 오류를 직접 겨냥 |
| 2 | C: `DslSurface`, bridge 핸들 소유, 읽기 전용 allowlist | 불필요 | §7 CRITICAL 결정과 함께. MCP 인자 검증이 gate로 자동 적용됨 |
| 3 | D: Recipe MVP (핵심 시나리오 5~10개 직접 작성) | 불필요(`util.*`를 upstream builtin으로 가면 필요) | 자유형 code_run보다 먼저 켤 수 있는 경로 |
| 4 | Recipe 공급 자동화: 오프라인 생성, 실행 기록 추출 | 불필요 | 격리·승격 절차 포함 |
| 병행 | F: 선택 정확도 | 불필요 | 별도 트랙 |

## 10. 측정 계획

- `ptc_trust` 방식으로 세 가지를 비교한다: ReAct(baseline), 자유형 code_run, recipe.
- 지표: 정답률, **태그 없는 오답(`WRONG`) 수는 따로**, 태그된 실패와 재시도 수, LLM
  호출 수, 토큰, 툴 호출 수, 적용된 수리 수.
- 선택 정확도: 검색 recall@k, 객관식 선택 정확도, none 판정의 정밀도.
- 궤적 검증: 답이 맞아도 경로가 다르면(예: ID 하드코딩) 따로 센다
  (`ptc_live` 방식).
- 수치는 모델 버전과 함께 만료된다. 모델을 바꾸면 다시 측정한다.

## 11. 열린 질문

1. **Recipe admission 범위**: "1.0 동등성"(승인 불필요 툴 전체)으로 할지, 자유형
   code_run과 같은 읽기 전용 + gateway로 할지. 후자라면 TV 제어 recipe의 마지막
   동작 단계를 어떻게 처리할지.
2. **`util.*` 헬퍼**: code_run 표면의 가상 툴(argot)로 할지, upstream builtin(tini)으로
   할지. 툴 호출 예산을 쓸지 여부.
3. **§7 CRITICAL 대응 방향**: code_run에서 `action="call"`을 전면 금지할지, 툴 단위
   allowlist(C)로 갈지. `file_read` 경로 봉쇄를 broker 배선으로 할지 경로 접두사
   거부로 할지.
4. **structured output 지원**: 경량 LLM과 provider가 출력 제약(grammar/JSON schema)을
   지원하는지. 슬롯 채우기와 객관식 선택의 신뢰도에 직결된다.
5. **Recipe MVP 대상**: TV 제어 시나리오와 MCP 조회 시나리오 중 어느 것부터 할지.
6. **Recipe 노출 방식**: 부팅 때 개별 툴로 등록할지, 단일 `recipe_run` 디스패처로
   할지. 툴 정의 토큰과 선택 정확도 사이의 절충이다.