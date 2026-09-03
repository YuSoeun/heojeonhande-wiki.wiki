# 데이터 모델

[Home](Home) · ◀ [아키텍처](architecture) · [실패 처리](failure-modes) ▶

> [!TIP]
> 운영기관이 여러 곳인 역은 검색처를 "지하철" 값 하나로 묶으면 그중 하나만 나온다.
> 레지스트리를 평면 목록이 아니라 그래프로 두고, 순회 쿼리로 역과 노선에 딸린 검색처를 모두 찾는다.


홍대입구역은 2호선과 공항철도, 경의중앙선이 지나는 환승역이고 운영기관이 셋이다. 여기서 물건을 잃어버린 사람은 세 기관의 분실물 채널을 각각 확인해야 하고, 경찰청 습득물 조회까지 더하면 네 곳이다. 검색처를 "지하철"이라는 값 하나에 묶어두면 이 네 곳 중 하나만 나온다.

이 문서는 레지스트리를 그래프로 두는 이유와 스키마, 순회 방법을 다룬다. 시스템 구조는 [아키텍처](architecture)에 있다.

## 평면 목록이 깨지는 지점


초기 설계는 검색처마다 장소 유형 배열을 두는 방식이었다.

```yaml
id: seoul_metro_lost_found
place_types: [subway]        # ← 이 필드가 문제다
```

`place_type: subway`라는 정보만으로는 어느 운영기관을 골라야 하는지 알 수 없다. 서울교통공사인지 코레일인지 공항철도인지는 **역이 아니라 노선**이 결정하고, 환승역은 노선을 여럿 갖는다.

이 방식을 유지하면 역마다 예외 처리가 붙는다. "홍대입구역이면 세 기관", "왕십리역이면 네 기관" 같은 목록을 코드나 설정에 손으로 채워야 하고, 노선이 연장되거나 운영기관이 바뀔 때마다 그 목록을 다시 손본다.

## 그래프 스키마

<details>
<summary>그래프 스키마 펼치기</summary>


노드는 장소와 기관, 간선은 소속 관계, 잎은 실제 검색처다.

```mermaid
erDiagram
    place ||--o{ place_edge : "출발 노드"
    place ||--o{ place_edge : "도착 노드"
    place ||--o{ place_source : "보유"
    source ||--o{ place_source : "소속"

    place {
        text id PK "stn:hongdae-ipgu"
        text type "station, segment, line, operator, police, venue"
        text name "홍대입구역"
    }
    place_edge {
        text from_id FK
        text to_id FK
        text rel "serves, belongs_to, part_of, operated_by, jurisdiction"
    }
    source {
        text id PK "police_minwon24"
        text name
        text access "official_search, search_link, contact_only"
        text delegates_search_to "조회를 위임하는 다른 검색처"
        jsonb query_fields "채널 코드 매핑 포함"
        jsonb result_fields
        boolean detail_fetch "목록 뒤 상세 조회가 필요한가"
        text search_scope "exhaustive, sampled"
        text coverage_caveat "조회 범위의 구조적 한계"
        text privacy_rule "no_pii"
        int timeout_ms "기본 5000"
        text fallback "조회 실패 시 안내 문구"
        boolean enabled "기본 false"
        text vocabulary "layperson, product, official"
        text query_style "category_color, brand_model"
        text keyword_strategy "color_only, category_and_color, brand_model"
        jsonb primary_filters "필터별 신뢰 등급 포함"
        int max_terms "질의어 최대 단어 수"
        jsonb pickup_methods "visit, locker, delivery"
        text registration_url "분실 신고 등록 페이지"
        text registration_method "online, visit, phone"
        int retention_days "습득물 보관 기한"
    }
    place_source {
        text place_id FK
        text source_id FK
    }
```

`place`는 자기 자신을 참조하는 그래프이고, `place_edge`가 그 간선이다. 검색처는 `place_source`를 통해 장소나 기관에 붙는다.

### 노드 유형

| `place.type` | 의미 | 예시 id |
| --- | --- | --- |
| `station` | 역사 | `stn:hongdae-ipgu` |
| `segment` | 노선의 운영 구간 | `seg:seoul-9-phase23` |
| `line` | 노선 | `line:seoul-2` |
| `operator` | 운영기관 | `op:seoul-metro` |
| `police` | 관할 경찰서 | `police:mapo` |
| `venue` | 건물, 상점, 터미널 | `venue:coex` |

### 간선 유형

| `place_edge.rel` | 방향 | 의미 |
| --- | --- | --- |
| `serves` | 역 → 노선 | 이 역에 이 노선이 지난다 |
| `belongs_to` | 역 → 구간 | 이 역은 이 운영 구간에 속한다 |
| `part_of` | 구간 → 노선 | 이 구간은 이 노선의 일부다 |
| `operated_by` | 구간·노선 → 운영기관 | 이 구간을 이 기관이 운영한다 |
| `jurisdiction` | 장소 → 경찰서 | 이 장소의 관할 경찰서다 |

### 구간 노드가 필요한 이유

환승역이 노선 여럿을 갖는 문제는 `serves`로 풀린다. 반대 문제가 하나 더 있다. **노선 하나가 구간별로 갈리는 경우다.**

서울 지하철 9호선이 그렇다. 개화에서 신논현까지는 서울시메트로9호선이 맡고 유실물은 동작유실물센터로 가며, 언주에서 중앙보훈병원까지는 서울교통공사가 직영하고 유실물은 종합운동장유실물센터로 간다. 노선에 검색처를 붙이면 두 구간 중 한쪽은 반드시 틀린 답을 받는다.

이 구분은 이미 현장 데이터에 있다. 경찰 습득물 시스템의 보관장소 표기가 `동작유실물센터(9호선 1단계)`다. 괄호에 구간을 적어야 할 만큼 자주 헷갈리는 지점이라는 뜻이다.

```mermaid
flowchart LR
    S1["삼성중앙역<br/>stn:samseong-jungang"]
    S2["염창역<br/>stn:yeomchang"]

    G1["9호선 2·3단계<br/>seg:seoul-9-phase23"]
    G2["9호선 1단계<br/>seg:seoul-9-phase1"]
    L9["9호선<br/>line:seoul-9"]

    C1["종합운동장유실물센터"]
    C2["동작유실물센터"]

    S1 -->|belongs_to| G1
    S2 -->|belongs_to| G2
    G1 -->|part_of| L9
    G2 -->|part_of| L9
    G1 --> C1
    G2 --> C2

    classDef src fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    class C1,C2 src
```

구간이 나뉘지 않은 노선은 `belongs_to` 없이 `serves`만 쓴다. 구간 노드는 필요한 노선에만 만든다.

### 테이블 정의

```sql
-- 노드: 역, 구간, 노선, 운영기관, 관할 경찰서, 건물
create table place (
  id    text primary key,          -- 'stn:hongdae-ipgu'
  type  text not null,             -- station | segment | line | operator | police | venue
  name  text not null
);

-- 간선: 소속 관계
create table place_edge (
  from_id text references place(id),
  to_id   text references place(id),
  rel     text not null,           -- serves | belongs_to | part_of | operated_by | jurisdiction
  primary key (from_id, to_id, rel)
);

-- 잎: 실제 검색처
create table source (
  id            text primary key,  -- 'police_minwon24'
  name          text not null,
  access        text not null,     -- official_search | search_link | contact_only
  delegates_search_to text references source(id),   -- 조회를 위임하는 검색처
  query_fields  jsonb,             -- 통제 어휘를 채널 코드로 옮기는 매핑 포함
  result_fields jsonb,
  detail_fetch  boolean not null default false,     -- 목록 뒤 상세 조회가 필요한가
  search_scope  text not null default 'exhaustive', -- exhaustive | sampled
  coverage_caveat text,            -- 조회 범위의 구조적 한계 문구
  privacy_rule  text not null,     -- 'no_pii'
  timeout_ms    int  not null default 5000,
  fallback      text,              -- 조회 실패 시 안내 문구
  enabled       boolean not null default false,
  vocabulary    text,              -- layperson | product | official
  query_style   text,              -- category_color | brand_model
  keyword_strategy text,           -- color_only | category_and_color | brand_model
  primary_filters jsonb,           -- 필터명과 신뢰 등급
  max_terms     int,               -- 질의어 최대 단어 수
  pickup_methods jsonb,            -- visit | locker | delivery
  registration_url text,
  registration_method text,        -- online | visit | phone
  retention_days int
);

create table place_source (
  place_id  text references place(id),
  source_id text references source(id),
  primary key (place_id, source_id)
);

create index on place_edge (from_id);
create index on place_source (place_id);
```

기존 YAML의 `place_types` 필드는 사라진다. 그 정보가 `place_edge` 간선으로 옮겨갔기 때문이다.

### 검색처 컬럼이 늘어난 이유

첫 실사용 케이스를 수동으로 돌리면서 컬럼 일곱 개가 추가됐다. 전부 "없으면 사용자에게 틀린 말을 하게 되는" 항목이다.

| 컬럼 | 없으면 생기는 일 |
| --- | --- |
| `delegates_search_to` | 조회를 남에게 넘긴 채널을 따로 부른다. 같은 결과를 두 번 받아 중복 제거로 지운다 |
| `search_scope` | 표본만 본 채널에 `none`을 붙인다. "다 찾아봤다"는 거짓말이 된다 |
| `coverage_caveat` | 채널이 구조적으로 일부만 보여준다는 사실이 카드에서 사라진다 |
| `detail_fetch` | 목록에 없는 필드로 일치도를 계산하려다 아무것도 못 거른다 |
| `keyword_strategy` | 채널에 맞지 않는 조합으로 질의해 0건을 받는다 |
| `primary_filters` 신뢰 등급 | 값이 비어 있는 필터를 채워 결과를 조용히 0건으로 만든다 |
| `pickup_methods` | 물건을 찾고도 어떻게 받는지 안내하지 못한다 |

**`access` 값도 바뀌었다.** `official_api`는 실제와 맞지 않는다. 지금 연결 대상인 공공 채널은 API가 아니라 공개 검색 화면이므로 `official_search`로 쓴다.

`delegates_search_to`는 자기 참조다. 서울교통공사가 유실물 조회를 경찰 시스템으로 넘긴 관계를 그대로 표현한다. 조회는 위임받은 쪽에서 한 번만 하고, 결과 카드에는 두 기관을 함께 적는다. "경찰 시스템에서 조회했고 물건은 종합운동장유실물센터에 있다"가 사용자에게 필요한 한 문장이다.

`primary_filters`는 이름 목록이 아니라 등급이 붙은 객체다.

```json
{
  "category":      { "reliability": "reliable" },
  "date_range":    { "reliability": "reliable" },
  "region":        { "reliability": "reliable" },
  "region_detail": { "reliability": "sparse" },
  "item_name":     { "reliability": "sparse" }
}
```

`sparse`는 채널이 그 필드를 대부분 비워두고 운영한다는 뜻이다. 조회에 넣으면 결과가 0건이 되는데 에러가 나지 않아 아무도 눈치채지 못한다. 기본 질의에서는 빼고, 결과가 비었을 때 조건을 풀어 재조회하는 용도로만 쓴다.

</details>

## 라우팅은 순회

<details>
<summary>라우팅은 순회 펼치기</summary>


검색처 선택은 매핑이 아니라 그래프 순회다.

```mermaid
flowchart LR
    ST["홍대입구역<br/>stn:hongdae-ipgu"]

    L2["2호선<br/>line:seoul-2"]
    LA["공항철도<br/>line:arex"]
    LG["경의중앙선<br/>line:gyeongui"]
    PM["마포경찰서<br/>police:mapo"]

    OM["서울교통공사<br/>op:seoul-metro"]
    OA["공항철도㈜<br/>op:arex"]
    OK["코레일<br/>op:korail"]

    S1["seoul_metro_lost_found"]
    S2["arex_lost_found"]
    S3["korail_lost_found"]
    S4["police_minwon24"]

    ST -->|serves| L2
    ST -->|serves| LA
    ST -->|serves| LG
    ST -->|jurisdiction| PM

    L2 -->|operated_by| OM
    LA -->|operated_by| OA
    LG -->|operated_by| OK

    OM --> S1
    OA --> S2
    OK --> S3
    PM --> S4

    classDef src fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    class S1,S2,S3,S4 src
```

역 하나를 넣으면 노선과 운영기관을 거쳐 검색처 넷에 도달한다. 환승역이 특수 처리 없이 풀린다.

쿼리는 재귀 CTE 한 번이다. 자기 자신을 참조하며 반복 조회하는 SQL 구문이다.

```sql
with recursive reachable as (
  select id from place where id = 'stn:hongdae-ipgu'
  union
  select e.to_id from place_edge e join reachable r on e.from_id = r.id
   where e.rel in ('serves', 'belongs_to', 'part_of', 'operated_by', 'jurisdiction')
)
select distinct s.* from reachable r
  join place_source ps on ps.place_id = r.id
  join source s on s.id = ps.source_id
where s.enabled;
```

`union`을 쓰므로 이미 방문한 노드는 다시 확장되지 않는다. 그래프에 순환이 생겨도 쿼리가 멈춘다.

구현한 쿼리는 여기에 두 가지를 더 얹었다. `server/src/db/queries/reachable_sources.sql`에 있다.

- **출발지에서의 거리**와 **검색처가 붙어 있던 장소**를 함께 돌려준다. 같은 검색처가 여러 장소에 붙어 있을 때 가까운 쪽을 고르기 위해서다. 순수 함수 쪽도 같은 규칙을 쓰므로 둘의 답이 같다
- 거리를 함께 들고 다니면 `union`만으로는 순환이 끝나지 않는다. 같은 노드라도 깊이가 다르면 다른 행이 되기 때문이다. 그래서 지나온 길을 배열로 쌓고 이미 지난 노드로는 가지 않는다

**간선 허용 목록을 쿼리에 박아둔다.** 지금은 방향이 전부 좁은 쪽에서 넓은 쪽이라 목록 없이도 동작하지만, 반대 방향 간선을 하나라도 추가하면 순회 범위가 조용히 넓어진다. 운영기관에서 노선으로 가는 간선을 넣으면 역 하나에서 그 기관의 모든 노선을 거쳐 관계없는 검색처까지 도달한다.

### 분실 위치 유형에 따라 범위를 좁힌다

순회 결과가 곧 검색처 목록은 아니다. **열차에서 잃어버린 것과 역사 화장실에 두고 온 것은 후보 범위가 다르다.**

| `loss_site` | 검색처 범위 |
| --- | --- |
| `train` | 노선과 구간 전체, 종점역, 차량기지, 담당 센터 |
| `platform`, `concourse`, `facility` | **해당 역과 담당 센터로 한정** |

화장실에 두고 온 물건은 그 역을 벗어나지 않는 것이 정상 경로다. 미화 담당이 발견해 역무실로, 역무실에서 담당 센터로 간다. 이때 같은 노선의 다른 역 접수분은 후보가 아니라 노이즈다.

이 구분이 없으면 "같은 노선 위에 있으니 후보"라는 확장이 자연스럽게 일어난다. 실제 케이스에서 그렇게 잘못된 후보를 1순위로 올렸다. `loss_site`는 [아키텍처](architecture)의 `LostContext`에 있고, 라우팅 단계에서 순회 결과를 이 표대로 거른다.

### 순수 함수로 쓸 때

`routing/`은 순수 함수 영역이므로 데이터베이스를 직접 조회하지 않는다. 그래프를 메모리로 올린 뒤 인자로 받는다.

```ts
function selectSources(graph: RegistryGraph, placeId: PlaceId): SourceId[] {
  const reachable = traverse(graph, placeId);
  return graph.sourcesOf(reachable).filter((s) => s.enabled).map((s) => s.id);
}
```

그래프 전체가 노드 수천 개 수준이므로 메모리에 올려도 부담이 없다. 이렇게 두면 대화 재생 없이 수천 건을 단위 테스트로 돌릴 수 있다. 자세한 근거는 [아키텍처](architecture)의 순수 코어 절에 있다.

</details>

## 초기 데이터 출처


역과 노선, 운영기관은 손으로 채우지 않는다. 원본을 세 층으로 나눠 받는다.

| 층 | 원본 | 채우는 것 |
| --- | --- | --- |
| 뼈대 | 국가철도공단 [전국도시철도역사정보표준데이터](https://www.data.go.kr/data/15013205/standard.do) | `station`, `line`, `operator` 노드와 `serves`, `operated_by` 간선 |
| 구간 | 서울교통공사 [노선별 지하철역 정보](https://data.seoul.go.kr/dataList/OA-15442/S/1/datasetView.do) | `segment` 노드와 `belongs_to` 간선 |
| 검색처 | 국가철도공단 [역사별 유실물센터 정보](https://www.data.go.kr/data/15041684/openapi.do) | `source` 노드의 센터 위치와 연락처 |

표준데이터의 제공 항목은 역번호, 역사명, 노선번호, 노선명, 환승역 구분과 환승 노선, 위경도, 운영기관명, 도로명주소, 전화번호다. 환승 노선이 별도 필드로 있어 홍대입구역 같은 다중 노선 역이 별도 조인 없이 풀린다. 코레일 광역철도와 공항철도도 범위에 들어가므로 §1의 네 기관 예시가 한 원본에서 나온다. XLSX 1,073행, 이용허락범위 제한 없음, 데이터기준일 2025-12-05 (2026-08-18 확인).

표준데이터에는 운영 구간 개념이 없다. 9호선을 개화~신논현과 언주~중앙보훈병원으로 가르는 근거는 서울교통공사 데이터셋의 제공 범위에서 나온다. 이 데이터셋이 1~8호선과 9호선 2~3단계(언주~중앙보훈병원)만 담으므로, **포함 여부 자체가 구간 경계다.** 공공누리 1유형이고 OpenAPI로 받는다. (2026-08-18 확인)

역별 담당 유실물센터는 국가철도공단 오픈API로 받는다. 도시·광역철도의 노선별, 역사별 유실물센터 위치와 연락처를 준다. JSON과 XML로 제공하고 활용신청이 필요하며, 이용허락범위 제한 없음, 최근 수정일 2025-11-17이다 (2026-08-18 확인).

다만 이 API가 채우는 범위는 센터의 위치와 연락처까지다. **온라인 조회 경로와 `registration_method`, 운영시간, 그리고 한 노선이 구간별로 다른 센터로 가는 관계는 여기에 없다.** 9호선이 그 경우다. 그 부분은 각 기관 공지와 경찰청 유실물 종합관리시스템의 지하철 안내를 근거로 직접 등록하고, 등록 결과는 무결성 검사의 틀린 센터 도달로 지킨다.

역 전화번호는 [서울교통공사 역주소 및 전화번호](https://data.seoul.go.kr/dataList/OA-12035/S/1/datasetView.do)에서 받는다. 실제 케이스에서 역 번호를 공식 출처로 확인하지 못해 교차 확인 안내로 대신한 적이 있다. 결과 카드가 전화번호를 제시하는 이상 출처가 확인된 번호만 쓴다.

세 원본 모두 활용신청이 필요하다. 그래서 첫 시드는 손으로 채웠다. 범위는 마포구 일대와 9호선 구간 경계이고, 이 문서가 다루는 두 경우를 모두 담는다. 환승역이 노선 여럿을 갖는 경우는 공덕역이, 노선 하나가 구간별로 갈리는 경우는 신논현역과 언주역이 맡는다. 원본을 받으면 이 시드를 적재 결과로 갈아끼운다.

적재 시 주의가 하나 있다. **운영기관명이 문자열이라 표기가 흔들린다.** 적재 스크립트에 정규화 매핑 표를 두고, 매핑에 없는 기관명을 만나면 건너뛰지 말고 실패시킨다. 조용히 넘기면 그 노선의 역들이 운영기관 간선 없이 적재되고, 무결성 검사의 도달 불가 역에서야 드러난다.

## 저장 위치와 편집 경로


노드 수백에서 수천 개의 정적 그래프다. 전용 그래프 데이터베이스는 필요 없다.

| 단계 | 저장 방식 | 편집 방법 |
| --- | --- | --- |
| 초기 | YAML 한 파일, 빌드 시 테이블 적재 | 저장소에서 직접 편집, git diff로 검토 |
| 확장 | Postgres 정본 | 운영 화면 또는 스프레드시트에서 CSV 변환 |

지금은 초기 단계다. 시드는 `server/src/sources/registry/seoul.yaml` 한 파일이고, `npm run seed:sql`이 그 파일을 읽어 적재 SQL을 표준 출력에 쓴다.

```bash
cd server
npm run seed:sql > seed.sql
psql "$DATABASE_URL" -f src/db/migrations/001_graph.sql -f seed.sql
```

적재 스크립트가 데이터베이스에 직접 붙지 않는 이유가 있다. **무엇이 들어갈지 사람이 먼저 보고, 실행 중인 Postgres 없이도 여기까지 검증된다.** 스크립트는 SQL을 내기 전에 무결성 검사 넷을 돌리고, 하나라도 걸리면 아무것도 내지 않고 종료 코드 1로 끝난다. 깨진 그래프를 적재하면 사용자만 검색처 하나를 덜 보게 된다.

SQL은 지우고 다시 넣는 방식이다. YAML이 정본인 동안에는 데이터베이스에만 있는 행이 없어야 맞다. Postgres가 정본이 되는 단계에서 이 방식을 버리고 변경분만 반영한다.

비개발자가 편집할 경로는 스프레드시트가 현실적이다. 역과 노선 매핑은 행이 수백 개인 표 형태라 스프레드시트가 다루기 가장 편하고, CSV로 뽑아 적재 스크립트에 넣으면 된다.

## 무결성 검사


그래프가 조용히 깨지는 경우가 있다. 노선을 추가하고 운영기관 간선을 빠뜨리면 그 노선이 지나는 역에서 채널 하나가 사라지는데, 에러는 나지 않는다.

정적 검사 네 개를 상시로 돌린다. 대화를 재생하지 않으므로 가장 싸고 가장 먼저 돈다.

- **고아 노드**: 어떤 간선에도 연결되지 않은 `place`
- **도달 불가 역**: `type = 'station'`인데 검색처 하나에도 도달하지 못하는 노드
- **틀린 센터 도달**: `segment` 노드 없이 운영기관 둘 이상에 도달하는 `line`
- **구간 누락 역**: `segment`가 정의된 노선인데 `belongs_to` 간선이 없는 역

세 번째가 이번에 추가된 이유가 있다. **도달 불가 역 검사는 "아무 데도 못 간다"만 잡고 "엉뚱한 데로 간다"는 못 잡는다.** 9호선에 구간 노드 없이 센터를 붙여두면 모든 역이 검색처에 도달하므로 기존 검사는 통과한다. 사용자만 틀린 센터에 전화한다.

이 검사는 역이 아니라 노선을 본다. 처음에는 같은 노선의 역끼리 도달 검색처를 비교하려 했는데, 그러면 환승역마다 걸린다. 공덕역은 5호선과 6호선, 경의중앙선, 공항철도를 함께 갖고 상수역은 6호선만 갖는다. 둘의 도달 집합이 다른 것은 6호선이 깨져서가 아니라 공덕역이 환승역이어서다.

노선 쪽에서 보면 이 잡음이 없다. **운영기관이 갈리는 노선은 반드시 구간으로 나눠야 한다.** 9호선이 그렇고 1호선과 4호선도 그렇다. 나누지 않은 채 두면 한쪽 구간의 역들이 예외 없이 틀린 센터를 받는다.

못 잡는 경우도 하나 있다. 운영기관이 하나인 노선에 센터를 잘못 붙인 경우는 그래프만 봐서는 알 수 없다. 모든 역이 같은 곳에 도달하므로 그래프 안에 어긋남이 없기 때문이다. 그쪽은 검증 하네스가 기대값과 대조해 잡는다.

네 검사는 검증 하네스의 1단에 둘 예정이다. 하네스가 검색처 기대값을 이 그래프에서 도출하므로, 그래프가 틀리면 기대값도 같이 틀린다. 그래서 무결성 검사와 하네스 채점은 짝으로만 성립한다.

## 다른 저장 방식을 고르지 않은 이유


**n8n.** n8n의 그래프는 노드가 처리 단계인 실행 흐름 그래프이고, 여기 필요한 건 노드가 역과 운영기관인 데이터 그래프다. 종류가 다르다. 역 수백 개를 워크플로 캔버스의 노드로 그리면 편집이 불가능하고, "홍대입구역에서 도달 가능한 검색처 전부"를 묻는 질의도 되지 않는다. 실행해야만 답이 나온다.

**전용 그래프 데이터베이스.** Neo4j 같은 도구는 노드가 수백만 개이고 깊이가 예측 불가능한 순회에서 값을 한다. 여기는 노드 수천 개에 깊이 3이다. Postgres의 재귀 CTE로 충분하고, 이미 세션과 이력을 Postgres에 두므로 저장소를 하나 더 늘리지 않는다.

**GraphRAG와 지식 그래프.** 검색 대상이 문서 코퍼스가 아니라 구조화된 레지스트리다. 임베딩할 비정형 텍스트가 없어서 벡터 검색이 얹힐 자리가 없다.

**룰 엔진.** "지하철이면 운영기관 채널" 같은 규칙이 이미 `place_edge` 간선으로 표현된다. 룰 엔진을 넣으면 규칙이 그래프와 룰 파일 두 군데로 갈라지고, 둘이 어긋났을 때 어느 쪽이 정본인지 모르게 된다.

---

[Home](Home) · ◀ [아키텍처](architecture) · [실패 처리](failure-modes) ▶

이 페이지는 저장소의 [`docs/data-model.md`](https://github.com/YuSoeun/heojeonhande/blob/main/docs/data-model.md) 에서 생성된다.
위키에서 직접 고치면 다음 동기화에 덮어써지므로 저장소 쪽을 고친다.