# 질의어 생성

[Home](Home) · ◀ [실패 처리](failure-modes) · [Dify Workflow 3종](dify-workflows) ▶

> [!TIP]
> 같은 물건도 채널마다 등록하는 어휘가 달라서, 검색어 하나를 그대로 모든 채널에 던지면 어느 쪽에서도 걸리지 않는다.
> 사진과 대화에서 뽑은 물건 정보를 채널별 통제 어휘로 갈라 쓴다.

레이밴 웨이페어러를 잃어버린 사람이 사진을 올렸다. 이 사진 하나로 만들어야 할 검색어는 채널마다 다르다. 경찰 습득물 조회에는 분류를 `기타물품 > 안경`으로 고르고 키워드에 `갈색` 한 단어만 넣어야 하며, 당근에는 `레이밴 웨이페어러`라는 제품명을 넣어야 한다.

**같은 물건인데 채널마다 등록 어휘가 다르기 때문이다.** 경찰 습득물 시스템에 올라오는 물건은 습득한 일반인이나 역무원이 본 대로 적는다. 브랜드를 모르거나 적을 이유가 없으니 색과 종류로 쓴다. 당근에 올라오는 물건은 팔려는 사람이 적으므로 제품명이 정확하다. 검색 방식도 다르다. 공공 채널은 분류와 기간, 장소로 좁힌 뒤 목록을 훑는 구조라 키워드가 짧을수록 잘 걸리고, 당근은 키워드 검색이 주력이라 제품명이 길어도 된다.

하나의 검색어를 모든 채널에 그대로 던지면 어느 쪽에서도 안 걸린다. 이 문서는 사진과 대화에서 물건 정보를 뽑아 채널별 질의어로 갈라내는 과정을 다룬다.

- 채널별 어휘 성향이 어디 저장되는지는 [데이터 모델](data-model)에 있다
- 생성된 질의어가 어떻게 병렬 호출되는지는 [실패 처리](failure-modes)에 있다

## 이미지에서 질의어까지

<details>
<summary>이미지에서 질의어까지 펼치기</summary>

```mermaid
flowchart TB
    TXT["대화 텍스트<br/>어제 홍대입구역에서 갈색 안경"]

    subgraph inside["경계 안, 이미지 원본이 존재하는 범위"]
        UP["사용자 업로드"]
        EX["EXIF 제거<br/>GPS·촬영시각·기기정보"]
        ST[("세션 스토리지<br/>TTL 후 삭제")]
        VI["비전 모델 호출<br/>시각 속성 추출"]
        NM["통제 어휘 매핑"]
        IP["ItemProfile<br/>중립 표현"]
        QB["buildQuery<br/>채널별 질의어 생성"]
    end

    subgraph outside["경계 밖, 외부로 나가는 것"]
        SQ["SourceQuery<br/>텍스트만"]
        EXT["외부 검색처"]
    end

    UP --> EX
    EX --> ST
    EX --> VI
    VI --> NM
    TXT --> NM
    NM --> IP
    IP --> QB
    QB --> SQ
    SQ --> EXT

    classDef pure fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    classDef danger fill:#ffebee,stroke:#c62828
    class NM,QB pure
    class UP,EX,ST danger
```

붉은 세 노드가 이미지 원본을 다루는 구간이다. **원본은 이 구간을 벗어나지 않는다.** 외부 검색처로는 초록 구간에서 만들어진 텍스트만 나간다.

</details>

## 개인정보 경계

사진은 텍스트보다 위험하다. 사용자가 의도하지 않은 정보가 함께 담기기 때문이다.

| 위험 | 예시 | 처리 |
| --- | --- | --- |
| EXIF 위치 | 촬영한 집 주소의 GPS 좌표 | 서버 진입 즉시 제거 |
| EXIF 시각 | 촬영 시각, 기기 모델, 일련번호 | 서버 진입 즉시 제거 |
| 화면에 찍힌 것 | 지갑 사진 속 신분증, 배경의 얼굴이나 차량 번호판 | 원본을 외부로 보내지 않음 |
| 재식별 | 같은 사진이 다른 서비스에도 올라가면 대조 가능 | 원본을 외부로 보내지 않음 |

경계를 넘는 것과 넘지 않는 것을 명시한다.

| | 외부 검색처로 나감 | 경계 안에만 존재 |
| --- | --- | --- |
| 이미지 원본 | 아니오 | 예, 세션 스토리지 |
| EXIF 메타데이터 | 아니오 | 아니오, 즉시 폐기 |
| 통제 어휘 (`glasses`, `brown`) | 예 | |
| 식별 특징 자유 텍스트 (`별 스티커`) | 예 | |
| 분실 시각과 장소 | 예, 사용자가 대화에서 말한 값만 | |

> [!WARNING]
> EXIF 촬영 위치를 분실 장소로 쓰지 않는다.

기술적으로는 가능하지만 사용자가 말하지 않은 위치 정보를 검색어에 넣는 것이고, 대개 물건을 잃어버린 곳이 아니라 사진을 찍은 곳이다. 분실 장소는 대화에서 받은 값만 쓴다.

이미지 원본의 보관 기한은 세션 종료 후 24시간을 초기값으로 둔다. 실측이 아니라 제안값이며, 사용자가 결과 카드를 다시 보러 오는 실제 간격을 보고 조정한다.

## ItemProfile

<details>
<summary>ItemProfile 펼치기</summary>

이미지와 대화에서 뽑은 결과를 하나의 중립 구조로 모은다. 채널에 독립적인 표현이다.

```ts
type ItemProfile = {
  category: ItemCategory;          // 통제 어휘
  brand?: string;                  // 'Ray-Ban'
  model?: string;                  // 'Wayfarer'
  colors: ColorTerm[];             // 통제 어휘
  material?: MaterialTerm;         // 통제 어휘
  marks: string[];                 // 자유 텍스트, '별 스티커'
  origin: 'image' | 'text' | 'both';
  confidence: Partial<Record<ExtractedField, number>>;     // 0.0 ~ 1.0
};

type ExtractedField = 'category' | 'brand' | 'model' | 'colors' | 'material' | 'marks';
```

**`category`, `colors`, `material`은 반드시 통제 어휘여야 한다.** 통제 어휘는 미리 정한 값 목록 안에서만 고르는 방식이다. 여기가 자유 텍스트면 채널별 매핑이 성립하지 않는다. 비전 모델이 "짙은 갈색 뿔테"라고 반환하면 `colors: ['brown']`, `material: 'acetate'`, `category: 'glasses'`로 정규화한 뒤 저장한다.

`marks`만 자유 텍스트로 둔다. "왼쪽 다리에 테이프 감김" 같은 식별 특징은 미리 목록화할 수 없고, 일치도 계산에만 쓰이지 질의어에는 거의 안 들어간다.

`confidence`가 필요한 이유는 비전 추출이 틀릴 수 있기 때문이다. 신뢰도가 낮은 필드는 질의어에서 빼거나 사용자에게 확인을 받는다. 임계값은 0.7을 초기 제안값으로 둔다.

### 통제 어휘

카테고리는 분실물 통계에서 빈도가 높은 것부터 채운다. 아래는 형식을 보이기 위한 초기 목록이고 구현 시 확장한다.

| 어휘 종류 | 값 |
| --- | --- |
| `ItemCategory` | `earphones`, `phone`, `wallet`, `bag`, `glasses`, `keys`, `card`, `umbrella`, `clothing`, `laptop` |
| `ColorTerm` | `black`, `white`, `gray`, `brown`, `navy`, `blue`, `red`, `pink`, `green`, `yellow`, `beige`, `silver`, `gold` |
| `MaterialTerm` | `leather`, `fabric`, `metal`, `plastic`, `acetate`, `silicone` |

색을 열세 개로 제한하는 이유는 습득자가 그 이상으로 세분해서 적지 않기 때문이다. "버건디"로 등록된 지갑을 찾으려고 `burgundy`로 검색하면 `빨간 지갑`으로 등록된 것을 놓친다.

</details>

## 채널별 질의어 생성

<details>
<summary>채널별 질의어 생성 펼치기</summary>

```mermaid
flowchart LR
    IP["ItemProfile<br/>category glasses<br/>brand Ray-Ban<br/>model Wayfarer<br/>colors brown"]

    IP --> B1["police_minwon24<br/>layperson · color_only"]
    IP --> B2["민간 공개 검색처 (승인 후)<br/>product · brand_model"]
    IP --> B3["seoul_metro_lost_found<br/>조회 위임"]

    B1 --> Q1["분류 기타물품>안경<br/>키워드 갈색<br/>기간 8/10~8/12"]
    B2 --> Q2["레이밴 웨이페어러<br/>키워드 검색 (승인 후)"]
    B3 --> Q3["질의어 없음<br/>기관명·연락처만 표시"]

    classDef q fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    class Q1,Q2,Q3 q
```

같은 `ItemProfile` 하나가 채널 프로파일에 따라 서로 다른 질의어 셋으로 갈라진다.

### 생성 함수

질의어 생성은 순수 함수다. 외부와 대화하지 않으므로 대화 재생 없이 수천 건을 단위 테스트로 돌릴 수 있다.

```ts
function buildQuery(
  profile: ItemProfile,
  sourceProfile: SourceQueryProfile,   // 레지스트리에서 온 채널 성향
  context: LostContext,                // 분실 시각, 장소
): SourceQuery;
```

`SourceQueryProfile`은 `source` 테이블의 컬럼에서 온다. 채널별 어휘 성향은 코드가 아니라 데이터이므로 운영자가 조정한다. 컬럼 정의는 [데이터 모델](data-model)에 있다.

| 프로파일 필드 | 의미 |
| --- | --- |
| `vocabulary` | `layperson`은 일상어, `product`는 제품명, `official`은 기관 분류어 |
| `query_style` | `category_color`는 종류와 색 조합, `brand_model`은 브랜드와 모델명 |
| `keyword_strategy` | 키워드 칸에 실제로 무엇을 넣을지. `color_only`, `category_and_color`, `brand_model` |
| `primary_filters` | 필터별 신뢰 등급. `reliable`인 것만 기본 질의에 넣는다 |
| `max_terms` | 질의어에 넣을 최대 단어 수 |

### 종류는 필터로, 키워드는 색 하나만

`query_style`과 `keyword_strategy`를 나눈 이유가 있다. **분류 필터가 있는 채널에서는 종류를 키워드에 넣으면 안 된다.**

경찰 습득물 검색에서 실측한 결과다. 같은 기간, 같은 지역에서 습득물명에 `갈색 안경`을 넣으면 0건이고 `갈색`만 넣으면 9건이다. 등록자가 "네모난 갈색 안경", "뿔테(갈색) 돋보기"처럼 자유롭게 적기 때문에 두 단어를 붙이면 그 순서로 적힌 것만 걸린다.

이 채널의 올바른 질의는 분류 필터로 `기타물품 > 안경`을 고르고, 키워드에는 `갈색` 하나만 넣는 것이다. 그래서 `keyword_strategy: color_only`이고 `max_terms: 1`이다.

### 브랜드를 어디에 넣고 어디에 넣지 않는가

브랜드를 알아내면 민간 채널의 재현율이 크게 오른다. 반대로 **공공 채널에서는 브랜드를 넣는 순간 0건이 된다.**

습득물 등록명은 주운 사람이나 역무원이 적는다. 브랜드를 모르거나 적을 이유가 없다. 실측에서 습득물 78건 중 브랜드가 붙은 것은 세 건뿐이었고, 브랜드명으로 전국을 조회하면 0건이었다.

| 쓰임새 | 브랜드 사용 |
| --- | --- |
| 공공 채널 질의어 | 넣지 않는다 |
| 민간 공개 검색 경로 | 제품명으로 넣는다 |
| 전화 확인과 신고서 특이사항 | **가장 강력한 식별 근거다** |

세 번째가 실제로 값을 한다. 안경테 안쪽 각인처럼 눈으로 바로 확인되는 정보는 색 대조보다 오답이 적다. 브랜드는 검색어가 아니라 **확인 근거**로 쓰는 것이 기본이다.

### 세 채널 생성 과정

같은 프로파일에서 세 질의어가 나오는 전체 과정이다.

```ts
const profile: ItemProfile = {
  category: 'glasses',
  brand: 'Ray-Ban',
  model: 'Wayfarer',
  colors: ['brown'],
  material: 'acetate',
  marks: [],
  origin: 'image',
  confidence: { category: 0.95, brand: 0.82, colors: 0.91 },
};

const context = { lostAt: '2026-08-11T19:00', placeId: 'stn:hongdae-ipgu' };
```

| 채널 | 프로파일 | 생성 결과 |
| --- | --- | --- |
| `police_minwon24` | `layperson`, `color_only`, 필터 `category`+`date_range`+`region`, 최대 1단어 | 분류 `기타물품 > 안경`, 키워드 `갈색`, 기간 `2026-08-10 ~ 2026-08-12`, 지역 `서울특별시` |
| `approved_private_public_search` | `product`, `brand_model`, 필터 `keyword`, 최대 4단어 | 키워드 `레이밴 웨이페어러` (승인 후) |
| `seoul_metro_lost_found` | 조회를 `police_minwon24`에 위임 | 질의어를 만들지 않는다. 결과 카드에 기관명과 연락처만 붙인다 |

세 번째 줄이 처음 설계와 달라진 부분이다. 서울교통공사는 자체 유실물 조회를 제공하지 않고 경찰 시스템으로 넘긴다. 두 채널에 각각 질의어를 만들어 병렬로 부르면 같은 데이터를 두 번 받는다. `delegates_search_to`가 있는 채널은 질의어 생성 대상에서 빠진다.

지역 표현도 바뀌었다. 처음에는 `마포구` 같은 구 단위를 넣으려 했지만, 이 채널의 지역 상세 칸은 대부분 비어 있어 넣는 순간 결과가 0건이 된다. `sparse` 등급이므로 기본 질의에서 빼고 시도 단위만 쓴다.

`brand`의 신뢰도가 0.82로 임계값 0.7을 넘었기 때문에 민간 채널 질의어에 브랜드가 들어갔다. 비전 모델이 브랜드를 확신하지 못했다면 그 질의어는 `갈색 뿔테 안경`으로 떨어진다.

</details>

## 통제 어휘를 채널 코드로 옮기기

통제 어휘는 우리 안에서만 쓰는 값이다. 외부 채널은 자기 코드를 요구한다. 경찰 습득물 검색은 대분류와 소분류를 코드로 받는다.

```yaml
queryFields:
  categoryMap:
    glasses:  { major: PRZ000, minor: PRZ700 }   # 기타물품 > 안경
    sunglass: { major: PRZ000, minor: PRZ600 }   # 기타물품 > 선글라스
  categoryFallbackMap:
    glasses:  { major: PRZ000, minor: PRZ600 }   # 도수 없는 안경이 선글라스로 등록되는 경우
  regionCode: LCA000                             # 서울
```

이 매핑은 코드가 아니라 데이터다. `seoul.yaml`의 검색처 행에 `queryFields`로 두고, `plan.ts`가 `channels.ts`의 성향(키워드 전략 등)과 합쳐 질의어를 만든다. 채널이 분류 체계를 바꾸면 코드가 아니라 이 데이터만 고친다.

위 코드값은 2026년 8월 30일에 실제 API로 확인했다. 분류·지역 필터는 응답에 반영된다. 색상코드(`FD_COL_CD`)도 서버가 걸러 주지만 질의어에 넣지 않는다. 라벨 하나에 코드가 여럿 붙어 있어(블랙은 `CL1002`와 `CL1043`, 그레이는 열 개 넘게) 한 코드만 걸면 같은 색의 나머지를 놓치고, 없는 코드를 넣으면 0건이 온다. 그래서 색은 어댑터가 응답을 받은 뒤 `clrNm`으로 거른다. 전체 코드표와 확인 방법은 [경찰청 습득물 조회 API](police-lostfound-api)에 있다.

**하나의 통제 어휘가 채널 코드 여러 개로 갈리는 경우가 있다.** 도수 없는 안경은 습득자가 선글라스로 등록할 수 있다. `glasses`로 조회할 때 `PRZ700`과 `PRZ600`을 함께 도는 것이 재현율에 유리하다. 매핑에 대체 코드를 함께 적어두고, 1차 조회가 비면 대체 코드로 한 번 더 본다.

## 채널이 돌려준 사진

<details>
<summary>채널이 돌려준 사진 펼치기</summary>

**사진은 우리가 보내는 것만 있는 게 아니다. 채널이 돌려주기도 한다.**

경찰 습득물 검색은 등록물마다 사진을 제공한다. 실측에서 82건 중 57건에 실물 사진이 있었다. 역 직원이 습득물을 등록할 때 사진을 함께 올리는 것이 원칙이기 때문이다.

지금까지의 설계는 사용자 이미지를 `ItemProfile`이라는 텍스트로 바꾼 뒤 텍스트로만 조회하고, 채널이 준 사진은 결과 카드에 표시만 했다. 그런데 등록명은 대부분 `안경`이고 색상 필드는 반투명 갈색을 흰색이나 노란색으로 적는다. **텍스트만으로는 후보가 좁혀지지 않는다.**

그래서 일치도 계산에 이미지 유사도를 넣는다. 개인정보 경계와 충돌하지 않는다.

```mermaid
flowchart LR
    subgraph inside["경계 안"]
        UI["사용자 사진<br/>임베딩"]
        CI["채널 사진<br/>임베딩"]
        SIM["유사도 계산"]
    end
    EXT["외부 검색처"]

    EXT -->|공개 이미지 URL| CI
    UI --> SIM
    CI --> SIM

    classDef pure fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    class SIM pure
```

- 사용자 사진은 여전히 경계 밖으로 나가지 않는다
- 채널 사진은 공개 URL이므로 우리 쪽에서 받아온다
- 비교는 양쪽 임베딩끼리 경계 안에서 한다. 외부로 나가는 것은 텍스트 질의어뿐이다

`NormalizedResult`에 `image_similarity`를 선택 항목으로 두고 일치 이유 표시에 "사진 유사"를 넣는다. 임계값은 실측 전까지 정하지 않는다.

주의할 점이 둘이다. 채널 사진을 서버에 캐싱하면 보관 기한과 약관 검토가 필요하다. 그리고 후보마다 이미지를 받아야 하므로 상세 조회와 같은 비용 문제가 생긴다. 상위 후보에만 적용한다. 예산 처리는 [실패 처리](failure-modes)에 있다.

</details>

## 이미지가 없을 때

**사진은 선택이다.** 대화만으로도 `ItemProfile`이 만들어져야 한다. 이 경로가 오히려 기본이고 이미지는 정확도를 올리는 보조 수단이다.

| 입력 | `origin` | 특징 |
| --- | --- | --- |
| 대화만 | `text` | `brand`와 `model`이 비는 경우가 많음. 사용자가 말한 만큼만 채워짐 |
| 이미지만 | `image` | `category`와 `colors`는 잘 나오지만 `marks`가 빔 |
| 둘 다 | `both` | 충돌 시 대화가 우선. 사용자가 직접 말한 것이 더 정확하다 |

충돌 처리에서 대화를 우선하는 이유는 사진이 잃어버린 물건 자체가 아닐 수 있기 때문이다. 같은 모델의 인터넷 사진이나 비슷한 물건을 올리는 경우가 있다. 사용자가 "검정색이었어요"라고 말했는데 사진이 흰색이면 검정을 쓴다.

## 검증 필요 항목

질의어 생성은 순수 함수이므로 대화 재생 없이 검증한다. 자동 채점 하네스와 실행 계약은 구현 시 확정하고, 여기서는 무엇을 검증해야 하는지만 적는다.

**질의어 정확도**

- 같은 `ItemProfile`이 채널 프로파일에 따라 다른 질의어를 낸다
- `max_terms`를 넘지 않는다
- 신뢰도가 임계값 미만인 필드는 질의어에 들어가지 않는다
- `keyword_strategy`가 `color_only`인 채널의 키워드에 종류가 들어가지 않는다
- `sparse` 등급 필터가 기본 질의에 들어가지 않는다
- `delegates_search_to`가 있는 채널에는 질의어를 만들지 않는다
- 공공 채널 질의어에 브랜드와 모델명이 들어가지 않는다

**개인정보 차단선**

- 아웃바운드 페이로드에 이미지 바이너리가 없다
- EXIF에서 나온 좌표나 시각이 질의어 어디에도 없다
- 대화에서 나온 전화번호 같은 값이 `marks`를 타고 새어나가지 않는다

**속성 기반**

- 통제 어휘 목록에 없는 값은 `ItemProfile`에 들어갈 수 없다
- 어떤 `ItemProfile`을 넣어도 모든 활성 채널에 대해 질의어 생성이 성공한다. 비어 있는 질의어를 만들지 않는다

---

[Home](Home) · ◀ [실패 처리](failure-modes) · [Dify Workflow 3종](dify-workflows) ▶

이 페이지는 저장소의 [`docs/query-building.md`](https://github.com/YuSoeun/heojeonhande/blob/main/docs/query-building.md) 에서 생성된다.
위키에서 직접 고치면 다음 동기화에 덮어써지므로 저장소 쪽을 고친다.