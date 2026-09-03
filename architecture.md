# 아키텍처

[Home](Home) · [데이터 모델](data-model) ▶

> [!TIP]
> 백엔드는 배포 단위 하나이고 폴더 여섯 개로 나뉜다.
> 그중 도메인 로직과 그래프 순회를 맡는 두 폴더는 HTTP, 데이터베이스, LLM 어느 것도 부르지 않는다.
> 채팅 UI 는 Dify 호스팅 챗 앱을 임베드하지 않고 Chat API 를 직접 부른다.


허전한데?의 백엔드는 배포 단위 하나다. 그 안에서 폴더 여섯 개가 각자 역할을 갖는데, 그중 둘은 외부와 아무 대화도 하지 않는다. HTTP도, 데이터베이스도, LLM도 부르지 않는다. 이 문서는 그 경계가 어디이고 왜 거기인지를 다룬다.

- 데이터 구조는 [데이터 모델](data-model)에 있다
- 실패 처리와 타임아웃은 [실패 처리](failure-modes)에 있다

## 시스템 구조

<details>
<summary>시스템 구조 펼치기</summary>


```mermaid
flowchart TB
    User(["사용자"])
    UI["Next.js 채팅 UI"]

    subgraph dify["Dify Chatflow, LLM 단계만 담당"]
        D1["분실 정보 추출<br/>개인정보 제거"]
        D2["결과 요약<br/>다음 행동 문구 생성"]
    end

    subgraph backend["백엔드 TypeScript, 배포 단위 1개"]
        C["chat/<br/>세션 관리"]
        R["routing/<br/>그래프 순회·우선순위"]
        S["sources/<br/>포트와 어댑터"]
        RS["results/<br/>정규화·중복제거·일치도"]
        AD["admin/<br/>추가 요청 검토"]
    end

    DB[("Postgres<br/>그래프·세션·이력·요청")]
    EXT["외부 검색처<br/>경찰민원24, 운영기관 채널"]

    User --> UI
    UI -->|HTTPS| D1
    D1 -->|HTTP 도구 호출| R
    R --> S
    S -->|병렬 호출| EXT
    EXT --> S
    S --> RS
    RS -->|정규화된 결과| D2
    D2 --> UI
    UI --> User
    R -.그래프 읽기.-> DB
    C --> DB
    AD --> DB

    classDef pure fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    classDef llm fill:#fff3e0,stroke:#ef6c00
    class R,RS pure
    class D1,D2 llm
```

초록색 두 모듈이 순수 함수 영역이다. 입력만으로 출력이 결정되고 외부에 아무 영향을 주지 않는 함수만 들어간다. 주황색 두 단계는 LLM이 담당한다.

**채팅 UI 는 Dify 호스팅 챗 앱을 임베드하지 않고 Chat API 를 직접 부른다.** 호스팅 챗 앱을 iframe 이나 버블 버튼으로 붙이면 화면을 빨리 낼 수 있지만, 손댈 수 있는 범위가 버튼 스타일과 위치 정도다. 말풍선 안에 검색처별 상태를 가진 결과 카드를 그릴 수 없다. 결과 카드는 이 서비스의 곁가지가 아니라 본체이므로, 임베드로 시작하면 결과 카드를 만드는 단계에서 프런트엔드를 통째로 다시 만들게 된다. 그래서 프런트엔드는 처음부터 자체 화면으로 두고 Dify 는 API 로만 부른다.

**Dify 안에 코드 단계를 많이 넣지 않는다.** 결정적 로직이 Dify 노드로 들어가면 중간 산출물을 밖에서 볼 수 없어 검증이 막힌다. Dify는 자연어를 다루는 양 끝만 맡고, 그 사이의 결정적 처리는 전부 백엔드가 가진다.

</details>

## 처리 파이프라인

<details>
<summary>처리 파이프라인 펼치기</summary>


README의 사용자 흐름은 그림이 아니라 코드 구조다. 각 단계를 입출력 타입이 정해진 파이프라인 단계로 구현하고, 단계 경계를 검증 경계와 일치시킨다.

```mermaid
flowchart LR
    P1["대화<br/>구조화 필드"] --> P2["필드<br/>검색처 목록"]
    P2 --> P2b["경과 시간·위치 유형<br/>우선순위 결정"]
    P2b --> P3["검색처<br/>병렬 호출"]
    P3 --> P3b["상위 후보<br/>상세 조회"]
    P3b --> P4["응답<br/>정규화"]
    P4 --> P5["중복 제거<br/>일치도 계산"]
    P5 --> P6["결과<br/>카드 문구"]

    classDef pure fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    classDef llm fill:#fff3e0,stroke:#ef6c00
    classDef io fill:#e3f2fd,stroke:#1565c0
    class P2,P2b,P4,P5 pure
    class P1,P6 llm
    class P3,P3b io
```

여덟 단계 중 넷이 순수 함수다. 이 넷이 전체 로직의 부피 대부분을 차지한다.

| 단계 | 구현 위치 | 순수 함수 | 검증 위치 |
| --- | --- | --- | --- |
| 대화 → 구조화 필드 | Dify | 아니오 | 2단, 대화 재생 |
| 필드 → 검색처 목록 | `routing/` | **예** | 1단, 단위 테스트 |
| 검색처 → 우선순위와 재조회 일정 | `routing/` | **예** | 1단, 단위 테스트 |
| 검색처 호출 | `sources/adapters/` | 아니오 | 어댑터 계약 테스트 |
| 상위 후보 상세 조회 | `sources/adapters/` | 아니오 | 어댑터 계약 테스트 |
| 응답 → 정규화 | `sources/` | **예** | 1단, 단위 테스트 |
| 중복 제거, 일치도 | `results/` | **예** | 1단, 단위 테스트 |
| 결과 → 카드 문구 | Dify | 아니오 | 2단, 대화 재생 |

### 두 단계가 늘어난 이유

**우선순위 단계는 시간과 위치를 다룬다.** 유실물은 역사, 유실물센터, 경찰서를 순서대로 지나간다. 분실 당일이면 역사가 1순위이고, 열흘이 지나면 경찰이 1순위다. 그런데 처음 설계는 장소만 보고 검색처를 골랐고, 시간은 질의어의 기간 필터로만 썼다. 그래서 분실 다음 날 역에 전화해 "없다"는 답을 들은 사용자에게 "역에 전화하세요"를 다시 권하는 일이 생긴다.

위치 유형도 여기서 쓴다. 열차에서 잃어버린 것과 역사 화장실에 두고 온 것은 후보 범위가 다르다. 범위 표는 [데이터 모델](data-model)에 있다.

**상세 조회 단계는 채널 사정이다.** 일치도에 필요한 필드가 목록 응답에 없고 상세 화면에만 있는 채널이 있다. 후보 수만큼 요청이 늘어나므로 상위 후보에만 적용하고, 예산은 [실패 처리](failure-modes)에서 따로 잡는다.

두 단계 모두 결과 카드를 늦추지 않는다. 우선순위는 호출 전에 끝나고, 상세 조회는 1차 카드를 낸 뒤 정렬만 갱신한다.

1단과 2단의 구분은 README의 품질 검증 절에 있다. 여덟 단계 중 여섯이 1단에서 끝나고, 대화를 재생해야 하는 것은 LLM이 붙은 양 끝뿐이다. 어댑터는 LLM이 붙지 않으므로 대화 대신 기록해둔 외부 응답으로 검증한다.

단계 경계가 검증 경계와 맞으면 실패가 어디서 났는지 추론하지 않고 중간 산출물 대조로 지목한다. 검증 하네스의 저장소와 실행 계약은 구현 시 확정한다.

### 대화에서 받는 맥락

`LostContext`는 검색처 선택과 우선순위에 함께 쓰인다.

```ts
type LostContext = {
  lostAt: string;                 // ISO 8601 구간
  placeId: PlaceId;
  loss_site: 'train' | 'platform' | 'concourse' | 'facility';
  placeDetail?: string;           // '역사 내 여자화장실'
  priorChecks: PriorCheck[];      // 사용자가 이미 확인한 채널
};

type PriorCheck = {
  channel: SourceId | 'station_phone';
  at: string;                     // 확인한 날짜
  result: 'none' | 'found' | 'unknown';
  callback_registered?: boolean;  // 그 채널에 연락 요청을 걸어뒀는가
};
```

**`priorChecks`가 없으면 서비스가 같은 곳을 다시 권한다.** 사용자가 이미 역에 전화했다면 서비스가 할 말은 "역에 전화하세요"가 아니라 "역 다음 단계인 센터에 전화하세요"다. 확인 결과의 해석도 달라진다. 분실 다음 날 역사 통화에서 "없다"는 답은 물건이 없다는 뜻이 아니라 아직 역사에 도착하지 않았거나 이미 센터로 넘어갔다는 뜻일 수 있다.

`callback_registered`는 채널이 제공하는 연락 요청을 걸어뒀는지를 담는다. 재조회 알림을 우리가 주기적으로 도는 것으로만 보면 놓치는 부분이다. 채널 쪽 연락 요청 등록도 유효한 다음 행동이고, 등록해둔 채널에 같은 안내를 반복하지 않아야 한다.

### 우선순위와 재조회 일정

두 함수 모두 순수 함수이고 같은 데이터를 쓴다.

```ts
function prioritize(sources: Source[], ctx: LostContext, now: string): RankedSource[];
function recheckSchedule(sources: Source[], ctx: LostContext): RecheckPoint[];

type RecheckPoint = {
  at: string;                 // 다시 볼 날짜
  source: SourceId;
  reason: string;             // '센터 보관 기한 만료로 경찰 이관 시점'
};
```

`prioritize`는 경과 일수와 `loss_site`, `priorChecks`를 보고 순서를 매긴다. 이미 확인한 채널은 뒤로 밀고, 위치 유형에 맞지 않는 채널은 감점한다.

`recheckSchedule`은 **레코드가 새로 생기는 시점**을 날짜로 돌려준다. 유실물은 이관될 때마다 새로 등록되므로 오늘 없는 물건이 다음 주에 나타날 수 있다. `source.retention_days`와 이관 단계로 계산한다. 사용자에게 "언제 다시 보면 되는지"를 날짜로 주는 것이 목적이다.

**이 값은 알림 시점이지 조회 주기가 아니다.** 조회는 그보다 자주 돌고, 조회할 때마다 사용자에게 알리지 않는다. 두 주기를 나누는 이유와 초기값은 운영 가이드에 있다.

</details>

## 검색처 경계의 포트와 어댑터

<details>
<summary>검색처 경계의 포트와 어댑터 펼치기</summary>


**검색처는 접근 방식이 넷인데 사용자에게는 하나의 결과 카드로 나가야 한다.** 이 지점에만 포트와 어댑터 구조를 쓴다. 외부 시스템을 인터페이스 뒤로 숨겨서 도메인 코드가 구현체를 모르게 하는 방식이다.

```mermaid
classDiagram
    class LostItemSearchPort {
        <<interface>>
        +SourceId id
        +search(query) Promise~SourceOutcome~
    }
    class OfficialSearchAdapter {
        +search(query) Promise~SourceOutcome~
        +fetchDetails(candidates) Promise~NormalizedResult[]~
    }
    class SearchLinkAdapter {
        +search(query) Promise~SourceOutcome~
    }
    class ContactOnlyAdapter {
        +search(query) Promise~SourceOutcome~
    }
    class DelegatingAdapter {
        +SourceId delegatesTo
        +search(query) Promise~SourceOutcome~
    }

    LostItemSearchPort <|.. OfficialSearchAdapter
    LostItemSearchPort <|.. SearchLinkAdapter
    LostItemSearchPort <|.. ContactOnlyAdapter
    LostItemSearchPort <|.. DelegatingAdapter

    note for OfficialSearchAdapter "공개 검색 화면을 호출해 실제로 조회한다"
    note for SearchLinkAdapter "조회는 못 하고 검색 링크 카드를 만든다"
    note for ContactOnlyAdapter "연락처와 방문 절차 카드만 만든다"
    note for DelegatingAdapter "조회를 다른 검색처에 넘기고 기관 정보만 붙인다"
```

`DelegatingAdapter`가 넷째로 들어온 이유는 실제 기관 관계 때문이다. 서울교통공사는 유실물 조회를 경찰 시스템으로 넘겼지만 물건은 자기 센터에 보관한다. **조회하는 곳과 수령하는 곳이 갈린다.** 이 어댑터는 위임받은 채널의 결과를 그대로 쓰고 보관 기관명, 연락처, 수령 방법만 얹는다. 같은 데이터를 두 번 받아 중복 제거로 지우는 낭비가 사라진다.

`OfficialSearchAdapter`에 `fetchDetails`가 붙은 것은 `source.detail_fetch`가 참인 채널 때문이다. 목록 응답에 일치도 계산에 필요한 필드가 없으면 상위 후보만 골라 상세를 한 번 더 부른다.

네 어댑터 모두 같은 포트를 구현하고 같은 `SourceOutcome`을 돌려준다.

```ts
interface LostItemSearchPort {
  readonly id: SourceId;
  search(q: LostItemQuery): Promise<SourceOutcome>;
}
```

`ContactOnlyAdapter`가 이 설계의 핵심이다. 조회가 불가능한 곳도 같은 포트를 구현하므로 도메인 코드에서 "이 검색처는 조회가 되나?" 하는 분기가 사라진다. 새 검색처를 추가하는 작업은 어댑터 하나와 레지스트리 행 하나이고, 코어는 건드리지 않는다.

`SourceOutcome` 타입 정의는 [실패 처리](failure-modes)에 있다.

</details>

## 순수 코어와 명령형 껍데기

<details>
<summary>순수 코어와 명령형 껍데기 펼치기</summary>


부작용이 없는 로직과 있는 로직을 폴더 단위로 가른다.

| 순수, 부작용 없음 | 명령형, 부작용 담당 |
| --- | --- |
| 그래프 순회 → 검색처 목록 | HTTP 호출 |
| 우선순위와 재조회 일정 계산 | 이미지 내려받기 |
| 응답 정규화 | 데이터베이스 조회 |
| 중복 제거 | LLM 호출 |
| 일치도 계산, 이미지 유사도 비교 | 로깅 |
| 개인정보 마스킹 → 검색어 생성 | 타이머와 타임아웃 |

이미지가 양쪽에 걸쳐 있다. **내려받는 것은 부작용이고 비교하는 것은 순수 함수다.** 채널 사진을 받아오는 일은 어댑터가 하고, 임베딩끼리의 유사도 계산은 `results/`에서 한다. 그래야 대화 재생 없이 수천 건을 단위 테스트로 돌릴 수 있다. 경계 설계는 [질의어 생성](query-building)에 있다.

### 의존 방향 규칙

**순수 코어는 `sources/adapters`와 데이터베이스를 import 하지 않는다.** 규칙을 글로만 두면 반년 뒤에 순수 함수 안에서 fetch를 부르고 있다. ESLint의 import 제한 규칙으로 강제한다.

```js
// server/eslint.config.mjs
{
  files: ['src/routing/**', 'src/results/**', 'src/sources/pure/**'],
  rules: {
    'no-restricted-imports': ['error', {
      patterns: [
        { group: ['**/sources/adapters/**'], message: '순수 코어는 어댑터를 import 하지 않는다' },
        { group: ['**/db/**', 'pg', 'postgres'], message: '순수 코어는 DB에 접근하지 않는다' },
        { group: ['**/chat/**'], message: '순수 코어는 세션 상태를 모른다' },
        { group: ['node:fs', 'node:http', 'node:https'], message: '순수 코어는 파일과 네트워크를 만지지 않는다' },
      ],
    }],
  },
}
```

### 순수 경계는 파일이 아니라 폴더다

위 표는 응답 정규화와 검색어 생성도 순수로 두는데, 둘 다 `sources/` 소속이다. 폴더 전체를 막으면 어댑터가 걸리고, 파일 이름을 하나씩 글롭에 적으면 새 파일이 늘 때마다 빠뜨린다.

그래서 `sources/pure/`를 둔다. 폴더에 넣는 것만으로 보호되고, 새 파일을 만드는 사람이 어느 쪽에 넣을지만 정하면 된다. `sources/` 안에서 명령형인 것은 `adapters/`와 `search.ts`, `plan.ts`다.

그래프 데이터가 필요한 순수 함수는 데이터를 인자로 받는다. 직접 조회하지 않는다.

```ts
// 이렇게 하지 않는다
async function selectSources(placeId: string) {
  const graph = await db.query(/* ... */);   // 부작용
  return traverse(graph, placeId);
}

// 이렇게 한다
function selectSources(graph: RegistryGraph, placeId: string): SourceId[] {
  return traverse(graph, placeId);           // 순수
}
```

### 이 분리가 주는 것

검증 비용이 직접 줄어든다. 그래프 순회와 중복 제거를 대화 재생 없이 수천 건 단위 테스트로 돌릴 수 있기 때문이다. 대화를 재생해야만 검증되는 것은 LLM이 개입하는 양 끝 두 단계뿐이다.

여기에 속성 기반 테스트가 얹힌다. 입력을 무작위로 생성해 불변 조건을 검사하는 방식이다.

- 모든 역 노드는 검색처 최소 하나에 도달한다
- 입력에 개인정보가 없으면 생성된 검색어에도 없다
- 중복 제거 결과는 입력 순서와 무관하다

세 번째가 특히 중요하다. 검색처를 병렬 호출하므로 응답 도착 순서가 매번 다른데, 순서에 따라 결과가 달라지면 검증 점수를 신뢰할 수 없다.

</details>

## 일치도는 점수보다 근거를 먼저 낸다


일치도 계산식은 아직 없다. 실제 데이터를 보기 전에 가중치를 정하면 첫 연동에서 전부 다시 바꾸게 되고, 그동안 나간 점수는 근거 없는 숫자다.

**그래서 겹친 칸을 그대로 근거 문자열로 내고, 정렬용 점수는 겹친 칸의 수로만 둔다.** 결과 카드가 사용자에게 요구하는 것도 몇 점인지가 아니라 왜 이 항목이 걸렸는지다. 색이 갈색으로 등록됨, 등록명에 Ray-Ban이 적힘 같은 문장이면 사용자가 스스로 판단한다.

임계값과 가중치는 실측 뒤에 붙인다. 그때까지 지키는 것이 셋이다.

- 근거가 없는 항목도 버리지 않고 뒤로만 민다. 등록명이 그냥 `안경`인 경우가 많아서 근거 없음이 다른 물건이라는 뜻은 아니다
- 점수가 같으면 최근 접수분을 앞에 두고, 그것도 같으면 채널 안 식별자 순으로 고정한다. 입력 순서에 기대지 않는다
- 브랜드는 질의어에서 빼되 확인 근거로는 쓴다. 습득물 등록명에 브랜드가 적히는 일은 드물지만 적혀 있으면 색 대조보다 강한 근거다

## 폴더 구조

<details>
<summary>폴더 구조 펼치기</summary>


기술 계층이 아니라 기능으로 자른다. 가로로 자르면 검색처 하나 추가할 때 폴더 셋을 열어야 하고, 세로로 자르면 `sources/` 안에서 끝난다.

```text
server/src/
├─ api/           조회 엔드포인트 하나
├─ chat/          대화 세션, Dify 연동
├─ extraction/    구조화 필드 타입과 검증
├─ routing/       그래프 순회               ← 순수
├─ sources/       포트, 어댑터, 레지스트리
│  ├─ port.ts
│  ├─ search.ts   병렬 호출과 시간 예산
│  ├─ plan.ts     레지스트리에서 채널 계획
│  ├─ pure/       질의어 생성, 개인정보 마스킹  ← 순수
│  ├─ adapters/
│  └─ registry/
├─ results/       중복 제거, 일치 근거, 다음 행동  ← 순수
├─ admin/         검색처 추가 요청 검토
├─ scripts/       생성기. 시드 SQL, 계약 내보내기
└─ shared/
   ├─ contract.ts 밖으로 나가는 계약. 아무것도 import 하지 않음
   └─ types.ts    서버 안에서만 쓰는 타입
```

저장소 최상위는 `server/`와 `web/` 둘뿐이다. 워크스페이스로 묶지 않고 npm 프로젝트를 둘로 유지한다. 잠금 파일과 의존성 트리가 각자 따로 있으므로 한쪽을 떼어내도 다른 쪽이 흔들리지 않는다. 그 대가로 타입 공유가 공짜로 오지 않는데, 아래처럼 푼다.

`api/`에 라우트가 하나뿐이라 `node:http`로 만든다. 경로 하나 때문에 프레임워크를 들이지 않는다. 라우트가 셋을 넘어가면 그때 다시 판단한다.

### 계약은 생성해서 건넨다

npm 프로젝트가 둘이라 화면이 `server/src/shared/contract.ts`를 직접 import 할 수 없다. 그렇다고 워크스페이스로 묶으면 떼어낼 여지가 사라진다. 그래서 복사하되, 복사를 사람이 하지 않는다.

```text
server/src/shared/contract.ts    정본. 손으로 고치는 유일한 파일
      │   npm run contract:emit
      ▼
web/lib/contract.ts              생성물. 커밋하지만 손대지 않는다
      │   web/lib/view-model.ts
      ▼
web/components/result/types.ts   화면이 쓰는 뷰 모델
```

**정본은 아무것도 import 하지 않는다.** 그래야 파일 하나를 그대로 옮겨도 해석된다. 백엔드는 `'./contract.ts'`처럼 확장자를 적는데 화면 tsconfig에는 그 설정이 없어서, import가 하나라도 생기면 조용히 깨진다. 생성 단계에서 막고 테스트로도 본다. 밖으로 나가지 않는 레지스트리 그래프, 어댑터 설정, 시간 예산은 `shared/types.ts`에 남는다.

복사본은 늘 어긋난다. 그래서 어긋남을 사람의 기억이 아니라 CI가 잡는다. `npm run contract:check`가 재생성 결과와 커밋본을 대조하므로, 계약을 고치고 생성을 잊으면 검사가 실패한다.

**화면은 계약을 그대로 쓰지 않는다.** 서버는 무엇을 확인했는지를 보내고 화면은 무엇을 보일지를 다루므로 겹치지 않는 것이 양쪽에 있다. 화면에만 있는 `pending`은 아직 안 본 것을 없다고 말하지 않으려고 두는 상태이고, 서버에만 있는 범위 한계와 수령 방법은 카드에 나가지 않는다. 두 모양을 잇는 곳이 `web/lib/view-model.ts` 하나뿐이라, 계약이 바뀌면 그 파일만 깨지고 컴포넌트는 그대로다.

</details>

## 다른 구조를 고르지 않은 이유


**전면 헥사고날과 클린 아키텍처 3계층.** `application`, `domain`, `infrastructure`를 파고 계층마다 매퍼를 두는 방식은 MVP 속도만 깎는다. 변화가 잦은 경계는 검색처 하나뿐이고, 나머지는 평범한 함수여도 된다. 포트와 어댑터를 그 한 경계에만 적용하는 것이 이 프로젝트의 선택이다.

**마이크로서비스.** 1인 개발에 코드가 아직 0줄이다. 배포 단위를 나누면 얻는 것 없이 운영 부담만 생긴다. 모듈러 모놀리스로 두되 폴더 경계를 명확히 하고, 나중에 쪼갤 필요가 생기면 그 경계를 따라 자른다.

**CQRS.** 읽기와 쓰기 모델을 분리하는 방식인데, 쓰기가 `pending_source_request` 생성과 세션 저장뿐이다. 분리할 쓰기 모델이 없다.

**이벤트 소싱.** 상태를 이벤트의 연속으로 저장하는 방식이다. 감사 로그 요구는 추가 전용 테이블로 충족되고, 상태를 이벤트에서 재구성할 필요가 없다.

**사가 패턴.** 분산 트랜잭션을 보상 트랜잭션으로 되돌리는 방식이다. 검색처 호출은 전부 읽기여서 되돌릴 것이 없다. 개념 자체가 성립하지 않는다.

**부패 방지 계층.** 외부 모델이 도메인으로 새어들어오지 못하게 막는 DDD 용어인데, 어댑터가 정확히 그 일을 한다. 같은 것에 이름을 둘 붙이면 나중에 둘을 다른 것으로 오해한다.

레지스트리 저장 방식에 관한 기각 근거는 [데이터 모델](data-model)에 있다.

---

[Home](Home) · [데이터 모델](data-model) ▶

이 페이지는 저장소의 [`docs/architecture.md`](https://github.com/YuSoeun/heojeonhande/blob/main/docs/architecture.md) 에서 생성된다.
위키에서 직접 고치면 다음 동기화에 덮어써지므로 저장소 쪽을 고친다.