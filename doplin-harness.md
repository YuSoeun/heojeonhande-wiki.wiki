# doplin 하네스

[Home](Home) · ◀ [경찰청 습득물 조회 API](police-lostfound-api) · [작업 기록 2026-09-02](work-log-2026-09-02) ▶

> [!TIP]
> `tsc`, `eslint`, `node --test`, `contract:check` 가 전부 통과해도 못 잡는 위반이 있다.
> 별도 저장소의 전용 평가·회귀 도구가 그 자리를 메우며, 이 저장소의 CI 파이프라인과는 따로 돈다.

`tsc`, `eslint`, `node --test`, `contract:check`가 전부 초록인 커밋을 하네스가
빨간불로 잡은 적이 있다. `channels.ts`에 채널 분류 코드를 문자열로 박은 것이
`arch.hardcoded_registry_ids` 위반이었다. 네 검사 어느 것도 이걸 못 잡는다.

**하네스는 heojeonhande 전용 평가·회귀 도구다.** 별도 저장소
(`doplin-harness`)에 있고, 이 저장소의 CI 파이프라인과는 따로 돈다. 이 문서는
하네스가 무엇을 검사하는지, 왜 판정을 이 저장소가 아니라 하네스가 갖는지, 그리고
쓰면서 부딪힌 마찰을 적는다.

## 4단 구성

검사를 성격이 아니라 무엇이 있어야 돌 수 있는가로 가른다.

| 단 | 필요한 것 | 잡는 것 |
| --- | --- | --- |
| 0단 구조 | 소스 트리와 레지스트리 파일 | 조용한 부패. 의존 역전, 구간 누락 역, 코드 하드코딩 |
| 1단 순수 코어 | 순수 함수 import | 로직 회귀. 질의어, 순서, 범위 |
| 2단 하네스 | 대상 시스템과 녹화된 카세트 | 대화 회귀. 추출, 개인정보, 응답 계약 |
| 3단 라이브 | 외부 네트워크 | 채널 변경. 폼 소실, 카세트 드리프트 |

지금 돌 수 있는 것은 0단뿐이다. `doplin check --arch`와 `doplin check --registry`.
1단은 순수 코어가 더 자라야 하고, 2단은 카세트가, 3단은 라이브 프로브가 필요하다.

## 판정을 하네스가 갖는 이유

이 저장소의 ESLint import 제한은 개발 중 즉시 피드백이 목적이다. 통과와 차단의
판정은 하네스가 한다. 규칙을 어기는 커밋과 규칙을 끄는 커밋이 같은 PR에 들어올 수
있기 때문이다. 대상 저장소 안에 판정이 있으면 그 저장소의 PR이 판정을 고칠 수
있고, 규칙이 사라진 것을 아무도 모른다.

## 자동 실행

`src/sources/**`나 `registry/*.yaml`을 편집하면 PostToolUse 훅
(`doplin-harness/hooks/check-after-edit.sh`)이 자동으로 돈다. 편집한 파일 경로로
스코프를 고른다.

- 레지스트리 YAML → `doplin check --registry`
- `src/routing/`, `src/results/`, `src/sources/` 등 → `doplin check --arch`

훅은 비차단이다. 편집은 이미 끝났고 실패만 알린다.

## 0단이 잡는 것

### 아키텍처 규칙 (`--arch`)

| 게이트 | 규칙 |
| --- | --- |
| `arch.violations` | 순수 영역이 어댑터·DB·세션을 import하지 않는다. 순환 의존과 고아 모듈 0건 |
| `arch.cycles` | 순환 의존 0건 |
| `arch.impure_globals` | 순수 영역에서 `Date.now()`, `new Date()`, `Math.random()`, `fetch` 금지 |
| `arch.hardcoded_registry_ids` | 검색처 ID와 채널 분류 코드는 소스에 박히지 않는다. 레지스트리에서만 온다 |
| `arch.access_adapter_mismatch` | `access` enum 값과 어댑터 구현체가 1대 1 |

`hardcoded_registry_ids`는 ts-morph로 소스 파일의 문자열 리터럴을 훑어서
정규식(`/^[A-Z]{2,3}[0-9]{3,4}$/`)과 대조한다. 테스트 파일과 레지스트리 로더는
예외다.

### 레지스트리 무결성 (`--registry`)

그래프 순회 4종(`graph.orphan_nodes`, `graph.unreachable_stations`,
`graph.wrong_center_reachable`, `graph.missing_segment_edges`)과 레지스트리 품질
검사. 하네스는 레지스트리 YAML을 직접 파싱하지 않고 이 저장소의 `loadGraph`를
그대로 부른다. 파싱은 정답이 하나뿐이라 두 벌을 유지할 이유가 없다. 대신 로더를
부른 직후 계약을 확인한다.

> [!WARNING]
> 노드 0개짜리 그래프는 어떤 검사도 안 걸려서 게이트 전부가 초록이므로, 빈 그래프는 통과가 아니라 실패로 본다.

## 사례: 채널 코드를 레지스트리로

경찰청 API 코드값(안경 `PRZ700`, 서울 `LCA000` 등)을 `channels.ts`의
`POLICE_QUERY_PROFILE`에 문자열로 넣었더니 `arch.hardcoded_registry_ids`가 7건
실패로 나왔다. 같은 시점에 `tsc`, `eslint`, `node --test` 154건, `contract:check`는
전부 통과였다.

수정은 `Source.queryFields`를 도입해 코드를 레지스트리로 옮기는 것이었다.

| 파일 | 추가 |
| --- | --- |
| `shared/types.ts` | `SourceQueryFields` 타입, `Source.queryFields` |
| `registry/load.ts` | `readQueryFields` / `readCategoryTable` 파서와 검증 |
| `sources/plan.ts` | `{ ...binding.queryProfile, ...source.queryFields }` 병합 |
| `registry/seoul.yaml` | `police_minwon24`에 `queryFields` 블록 |
| `sources/channels.ts` | 코드 제거, 성향(`keywordStrategy`, `maxTerms`)만 |

`docs/query-building.md`가 이미 `query_fields:`로 설계해 둔 것이라, 하네스가 새 요구를
만든 게 아니라 문서에만 있던 설계를 코드로 옮기게 밀어붙인 셈이다.

## 마찰과 한계

- **`arch.violations`(no-orphans)에 거짓 양성이 있다.** `budget.ts`,
  `shared/contract.ts`, `shared/josa.ts` 등이 import되는데도 고아 모듈로 잡힌다.
  dependency-cruiser가 `.ts` 확장자를 명시한 import를 못 따라가는 것으로 보인다.
  진짜 회귀를 가릴 위험이 있다.
- **`arch.access_adapter_mismatch`는 건너뛴다.** 이 스코프에서 하네스가 레지스트리
  경로를 못 받는다. 건너뜀은 통과가 아니라 안 돈 것이다.
- **건너뛴 게이트가 신호를 준다.** `registry.non_primary_enabled`는 "source에 grade
  열이 없다", `registry.enabled_missing_query_rules`는 "keywordStrategy, maxTerms
  열이 없다"고 알린다. `queryFields`처럼 성향값도 언젠가 레지스트리로 가야 한다는
  뜻이다.
- **훅이 `tsx`를 못 찾을 수 있다.** 훅은 `node --import tsx
  "$HARNESS_DIR/src/cli.ts"`를 실행하는데, `tsx`를 편집한 파일의 저장소 루트에서
  찾는다. 저장소 루트에 `node_modules`가 없으면 `ERR_MODULE_NOT_FOUND`가 나고 매
  편집마다 에러를 낸다.

## 게이트를 수동으로 돌리기

훅이 깨졌거나 특정 스코프를 직접 확인하고 싶으면 하네스 디렉터리에서 돌린다.

```sh
cd <doplin-harness 경로>
npm install                                   # 처음 한 번
DOPLIN_TARGET=<이 저장소 또는 워크트리 경로> ./bin/doplin check --arch
DOPLIN_TARGET=<이 저장소 또는 워크트리 경로> ./bin/doplin check --registry
```

리포트는 `doplin-harness/reports/check.json`에 남는다. 콘솔은 위반을 다섯 건까지만
보이므로 전체는 `--verbose`나 JSON으로 본다.

---

[Home](Home) · ◀ [경찰청 습득물 조회 API](police-lostfound-api) · [작업 기록 2026-09-02](work-log-2026-09-02) ▶

이 페이지는 저장소의 [`docs/notes/doplin-harness.md`](https://github.com/YuSoeun/heojeonhande/blob/main/docs/notes/doplin-harness.md) 에서 생성된다.
위키에서 직접 고치면 다음 동기화에 덮어써지므로 저장소 쪽을 고친다.