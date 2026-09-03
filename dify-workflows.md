# Dify Workflow 3종

[Home](Home) · ◀ [질의어 생성](query-building) · [경찰청 습득물 조회 API](police-lostfound-api) ▶

> [!TIP]
> 백엔드 `POST /search` 는 사람의 문장을 받지 않고 통제 어휘만 받는다.
> Dify 는 문장을 통제 어휘로 바꾸고, 결과를 다시 문장으로 바꾸는 양 끝만 맡는다.
> 그 사이 판단 로직은 Dify 가 아니라 코드에 둔다.

사용자가 "어제 홍대입구역에서 검정 에어팟 케이스를 잃어버렸어요"라고 적으면,
백엔드 `POST /search`는 그 문장을 못 받는다. 받는 것은 `category: 'earphones'`,
`colors: ['black']`, `placeId: 'stn:hongdae-ipgu'`, `lossSite: 'concourse'` 같은
통제 어휘뿐이다. 문장을 이 값으로 바꾸는 일, 그리고 결과 카드를 다시 사람 문장으로
바꾸는 일을 Dify Workflow 세 개가 맡는다.

이 문서는 세 Workflow의 입출력 계약과 노드 구성을 적는다. 백엔드를 도구로 붙이는
스키마는 [`server/openapi/search-tool.yaml`](https://github.com/YuSoeun/heojeonhande/blob/main/server/openapi/search-tool.yaml)에 있다.
타입 정본은 `server/src/extraction/types.ts`와 `server/src/shared/contract.ts`이고,
값 목록은 `server/src/extraction/vocabulary.ts`다. 이 문서와 코드가 어긋나면 코드가
정본이다.

## 세 Workflow가 놓이는 자리

```mermaid
flowchart LR
    U[사용자 발화] --> W2[정보 추출]
    U --> W1[장소 분류]
    W1 -->|getPlaces| P[(백엔드)]
    W1 --> M{필수 필드가 찼나}
    W2 --> M
    M -->|아니오| Q[누락 칸만 되물음]
    Q --> U
    M -->|예| S[postSearch]
    S --> P
    P --> R[SearchResponse]
    R --> W3[응답 포맷]
    W3 --> C[결과 카드 문구]
```

| Workflow | 입력 | 출력 | 백엔드 호출 |
| --- | --- | --- | --- |
| 장소 분류 | 발화 | `placeId`, `lossSite`, `placeDetail?` | `getPlaces` |
| 정보 추출 | 발화, 이미지 설명 | `ItemProfile`, `lostAt`, `priorChecks` | 없음 |
| 응답 포맷 | `SearchResponse` | 카드 문구 | 없음 |

장소 분류와 정보 추출은 병렬로 돈다. 둘 다 끝나 필수 칸이 차면 오케스트레이터가
`postSearch`를 부르고, 응답을 응답 포맷 Workflow에 넘긴다. 오케스트레이션 자체는
Workflow가 아니라 상위 Chatflow가 한다.

## 공통 원칙

**Dify는 자연어의 양 끝만 맡는다.** 값을 고르고 좁히고 순서를 매기는 일은 전부
백엔드에 있다. Workflow 안에 결정적 분기를 넣으면 중간 산출물을 밖에서 볼 수 없어
검증이 막힌다. 세 Workflow는 각각 LLM 노드 한둘과 그 앞뒤의 형변환 노드로만
이뤄진다.

**값은 통제 어휘 안에서만 낸다.** LLM이 "짙은 갈색 뿔테"라고 반환하면 그대로
내보내지 않고 `colors: ['brown']`, `material: 'acetate'`, `category: 'glasses'`로
정규화한다. 어휘 밖의 값을 내보내면 `POST /search`가 그 칸을 버리거나 400을 낸다.

> [!WARNING]
> 개인정보는 뽑지 않는다. 전화번호, 실명, 주민번호, 계정 아이디는 추출 대상이 아니다.

사용자가 적었더라도 `marks`나 `placeDetail`에 섞이지 않게 LLM 프롬프트에서
명시적으로 제외하고, 출력 스키마에도 자리를 두지 않는다.

**낮은 확신은 되묻지 않고 비운다.** 정보 추출은 칸마다 `confidence`를 매긴다.
`CONFIDENCE_THRESHOLD`(현재 0.7, 실측 전 제안값) 아래인 칸은 질의어에서 빠진다.
비전 추출이 틀릴 때 억지로 채우면 엉뚱한 물건을 찾는다.

## Workflow 1: 장소 분류

<details>
<summary>Workflow 1: 장소 분류 펼치기</summary>

### 하는 일

발화에서 분실 장소를 읽어 그래프 노드 `placeId`와 위치 유형 `lossSite`를 낸다.
"2호선 홍대입구역 개찰구 근처"는 `placeId: 'stn:hongdae-ipgu'`,
`lossSite: 'concourse'`가 된다.

### 입출력

입력은 사용자 발화 문자열이다. 출력은 아래 형태다.

```json
{
  "placeId": "stn:hongdae-ipgu",
  "lossSite": "concourse",
  "placeDetail": "3번 출구 개찰구"
}
```

- `placeId`는 `getPlaces` 응답의 `id` 중 하나여야 한다. 못 고르면 `null`을 내고
  오케스트레이터가 역 이름을 되묻는다.
- `lossSite`는 `train`, `platform`, `concourse`, `facility` 중 하나다.
- `placeDetail`은 선택이다. 역 안의 더 좁은 위치를 사용자 표현 그대로 담되
  개인정보는 뺀다.

### 노드 구성

1. `getPlaces` 도구 호출. 역 목록과 노선을 받는다. 지금은 17개라 통째로
   프롬프트에 넣는다. 역이 수백 개가 되면 발화에서 역명 후보를 먼저 뽑아
   목록을 좁힌다.
2. LLM 노드. 발화와 역 목록을 주고 `placeId`를 고르게 한다. 환승역이 노선으로
   갈리므로 발화에 노선 언급이 있으면 `lines`와 대조한다. "홍대역"처럼 실제
   역명과 다른 축약도 목록에서 가장 가까운 것을 고른다.
3. LLM 노드 또는 규칙 노드. 발화를 `lossSite` 한 값으로 분류한다. 기준은 아래.
4. 형변환 노드. 세 값을 JSON으로 묶는다. `placeId`가 목록에 없으면 `null`로
   바꾼다.

### lossSite 분류 기준

| 값 | 단서 | 예 |
| --- | --- | --- |
| `train` | 이동 중, 열차 안, 타고 가다가 | "지하철 타고 가다가", "2호선 안에서" |
| `platform` | 승강장, 스크린도어, 열차 기다리다가 | "승강장 의자에", "열차 기다리면서" |
| `concourse` | 대합실, 개찰구, 환승 통로, 계단 | "개찰구 나오면서", "환승하다가" |
| `facility` | 역 안 화장실, 물품보관함, 편의점, 엘리베이터 | "역 화장실에", "물품보관함 앞" |

`train`이면 백엔드가 노선 전체를 후보로 잡는다. 나머지 셋은 그 역과 담당 센터로
좁힌다. 애매하면 더 넓은 쪽인 `train`이 아니라, 사용자에게 "열차 안이었는지 역
안이었는지"를 한 번 되묻는다. 넓게 잡아 노이즈를 주는 것보다 낫다.

</details>

## Workflow 2: 정보 추출

<details>
<summary>Workflow 2: 정보 추출 펼치기</summary>

### 하는 일

발화와 이미지 설명에서 물건을 통제 어휘로 정규화하고, 분실 시각과 이미 확인한
채널을 읽는다.

### 입출력

입력은 사용자 발화와, 이미지가 있으면 비전 모델이 만든 설명 문자열이다. 출력은
`ItemProfile`에 `lostAt`과 `priorChecks`를 더한 형태다.

```json
{
  "profile": {
    "category": "earphones",
    "colors": ["black"],
    "brand": "Apple",
    "model": "AirPods Pro",
    "material": "silicone",
    "marks": ["앞면에 별 스티커"],
    "origin": "both",
    "confidence": { "category": 0.95, "colors": 0.9, "model": 0.6 }
  },
  "lostAt": "2026-08-30T18:00:00+09:00",
  "priorChecks": []
}
```

### 통제 어휘

| 칸 | 값 | 비고 |
| --- | --- | --- |
| `category` | earphones, phone, wallet, bag, glasses, keys, card, umbrella, clothing, laptop | 10종 |
| `colors` | black, white, gray, brown, navy, blue, red, pink, green, yellow, beige, silver, gold | 13종. 배열 |
| `material` | leather, fabric, metal, plastic, acetate, silicone | 선택 |
| `origin` | image, text, both | 이 정보를 어디서 얻었나 |

`brand`와 `model`은 자유 텍스트다. 공공 채널 질의어에는 안 들어가고 일치 근거에만
쓰인다. `marks`도 자유 텍스트이고 "왼쪽 다리에 테이프" 같은 것은 미리 목록화할 수
없다.

### 노드 구성

1. LLM 노드. 발화와 이미지 설명을 주고 위 어휘로 정규화한다. 어휘에 없는 색이나
   분류는 가장 가까운 값으로 옮기고, 도저히 없으면 그 칸을 비운다.
2. LLM 노드 또는 같은 노드의 추가 출력. 칸마다 `confidence`를 0.0에서 1.0으로
   매긴다. 이미지에서 얻어 흐릿한 칸은 낮게 준다.
3. 시각 파싱 노드. "어제 저녁", "오후 6시쯤"을 대화 시각 기준 ISO 8601로 바꾼다.
   구간이면 시작 시각을 쓴다.
4. `priorChecks` 노드. 사용자가 "역에 전화해봤는데 없대요"라고 하면
   `{ channel: 'station_phone', at: ..., result: 'none' }`을 만든다. 언급이 없으면
   빈 배열이다.
5. 형변환 노드. `profile`, `lostAt`, `priorChecks`를 묶는다.

### priorChecks를 챙기는 이유

`priorChecks`가 없으면 서비스가 같은 곳을 다시 권한다. 사용자가 이미 역에
전화했다면 할 말은 "역에 전화하세요"가 아니라 "역 다음 단계인 센터에 전화하세요"다.
분실 다음 날 역사 통화의 "없다"는 답은 물건이 없다는 뜻이 아니라 아직 역에 도착하지
않았거나 이미 센터로 넘어갔다는 뜻일 수 있다.

</details>

## Workflow 3: 응답 포맷

<details>
<summary>Workflow 3: 응답 포맷 펼치기</summary>

### 하는 일

`SearchResponse`를 사람이 읽는 카드 문구로 바꾼다. 검색처마다 출처, 확인 시각, 다음
행동을 반드시 함께 낸다.

### 입력

`postSearch`의 응답을 그대로 받는다.

```json
{
  "outcomes": [
    {
      "source": "police_minwon24",
      "sourceName": "경찰청 습득물 조회",
      "status": "found",
      "checkedAt": "2026-08-31T10:00:00+09:00",
      "nextAction": "아래 항목을 확인하고 보관 센터에 방문 문의하세요",
      "results": [
        {
          "externalId": "V0007664L08290004:1",
          "title": "이어폰",
          "storedAt": "CGV(청담씨네시티)",
          "filedOn": "2026-08-29",
          "matchReasons": ["색상 검정 일치", "분류 이어폰 일치"]
        }
      ]
    }
  ],
  "overallNextAction": null
}
```

### 렌더 규칙

- 카드마다 `sourceName`, `checkedAt`, `nextAction`을 낸다. `nextAction`은 선택
  항목이 아니다. `failed`인 채널일수록 사용자가 직접 움직여야 하므로 더 필요하다.
- `status`를 문구로 옮긴다. `found`는 "확인됨", `none`은 "이 채널에는 없음",
  `failed`는 "확인 못 함", `unsupported`는 "이 채널은 조회를 지원하지 않음".
  `none`과 `failed`를 뭉개지 않는다. 뭉개면 사용자가 미확인 채널을 확인 완료로
  읽는다.
- `results`의 각 항목은 `title`, `storedAt`, `filedOn`을 낸다. `matchReasons`가
  있으면 왜 걸렸는지 함께 낸다. 빈 배열이면 근거 문장을 만들지 않는다. 등록명이
  그냥 "이어폰"인 경우가 많아 근거가 없다는 것이 다른 물건이라는 뜻은 아니다.
- 점수를 만들지 않는다. 백엔드가 일치도 숫자를 보내지 않는 이유가 여기 있다.
  겹친 칸을 문장으로 내고 판단은 사용자에게 맡긴다.
- `coverageNote`가 있으면 그 채널 카드에 붙인다. "전산 등록분만 조회됨" 같은
  범위 한계다.

### overallNextAction

`found`가 하나도 없으면 백엔드가 `overallNextAction`을 채운다. 이때는 채널별 카드
아래에 판을 바꾸는 안내를 낸다.

- `registerLossReport`: 분실 신고 등록 링크와 이유. 미래에 등록될 습득물과 대조되는
  유일한 수단이다.
- `recheckSchedule`: "언제 다시 보면 되는지"를 날짜로. 유실물은 이관될 때마다 새로
  등록되므로 오늘 없어도 다음 주에 나타난다.
- `alternativePaths`: 접수 경로 밖의 채널. 미화 담당 보관분, 전산 등록 전인 지구대
  접수분 같은 것.

네 칸이 모두 비었다는 것은 정보가 없다는 뜻이 아니라 물건이 공식 처리 경로에 들어간
적이 없다는 정보다.

</details>

## 도구 연결

Dify 콘솔에서 연동 > Swagger API as Tool > Create a Swagger API as Tool에
[`server/openapi/search-tool.yaml`](https://github.com/YuSoeun/heojeonhande/blob/main/server/openapi/search-tool.yaml) 내용을 붙인다.
경로 세 개가 도구 세 개(`getPlaces`, `postSearch`, `getHealth`)로 잡힌다.

- `servers`의 `url`을 ngrok 고정 도메인으로 바꾼다. 발급 절차는
  배포에 있다.
- 인증은 공유 토큰 하나다. `/places`와 `/search`가 `Authorization: Bearer` 헤더를
  요구하고, 값은 `server/.env`의 `SEARCH_API_TOKEN`이다. `/health`는 컨테이너
  헬스체크가 부르는 자리라 검사하지 않는다.
- 토큰이 비어 있으면 백엔드가 인증을 요구하지 않는다. 로컬 개발은 그대로 열려 있고,
  켜는 건 공개 주소로 열 때뿐이다.

워크플로 DSL은 [`dify/`](https://github.com/YuSoeun/heojeonhande/tree/main/dify)에 있다. 콘솔의 스튜디오 > 생성 > DSL 파일
가져오기로 불러온다.

### 확인한 것 (2026-08-31)

- Dify 클라우드에서 `getPlaces` 테스트가 실제 응답을 받았다. Dify 클라우드에서
  터널을 거쳐 로컬 백엔드까지 왕복이 된다. 당시 터널은 cloudflared 임시 주소였고,
  지금은 ngrok 고정 도메인으로 바뀌었다.
- `postSearch` 테스트는 백엔드까지 도달했지만 400이 났다. Dify 도구 테스트 UI가
  중첩 객체 파라미터(`profile`, `context`)를 JSON 문자열로 직렬화해 보내기
  때문이다. `parseSearchRequest`가 문자열이면 한 번 풀도록 고쳐 이 경로도
  통과한다. 워크플로의 HTTP 노드는 본문을 직접 쓰므로 이 문제가 없다.

## 오케스트레이션 Chatflow

세 Workflow의 로직을 인라인한 advanced-chat 앱 `lost-item-orchestrator`가
프론트의 `POST /api/chat` 대상이다. DSL은 [`dify/lost-item-orchestrator.yml`](https://github.com/YuSoeun/heojeonhande/blob/main/dify/lost-item-orchestrator.yml),
그래프와 왕복 확인 결과는 [`dify/README.md`](https://github.com/YuSoeun/heojeonhande/blob/main/dify/README.md)에 있다. 지금은
선형이다. 되묻기 루프와 `POST /search` 400 분기(IF/ELSE)는 후속으로 둔다.

리드 문구를 쓰는 LLM 앞에 코드 노드(`code_summarize`)를 하나 끼워 건수를
미리 계산해 준다. LLM이 `results` 배열을 직접 세면 틀린다(2026-09-03, 실제
74건을 "총 50건"으로 잘못 셈). 파이썬으로 `outcomes`를 순회해 채널별·합계
건수 문자열을 만들고, 리드 문구 프롬프트는 그 값을 그대로 쓰게 했다.

## 아직 정하지 못한 것

- 도구 인증. `postSearch`를 공개 주소로 열 때 고정 토큰 헤더인지 Dify 자격 증명
  기능인지.
- 되묻기 루프. 필수 필드가 비면 다중 턴으로 되묻는 흐름. 지금은 `몸통 생성`이
  `{"error": ...}`를 내고 그 경로에서 워크플로가 실패한다.
- 이미지 입력 경로. 비전 모델이 Dify 안인지 밖인지, `origin` 값을 누가 채우는지.
- 역이 수백 개가 됐을 때 `getPlaces` 목록을 좁히는 방법. 발화에서 역명 후보를 먼저
  뽑는 노드가 필요하다.
- `lostAt`을 구간으로 받을지 시각 하나로 받을지. 지금 스키마는 시각 하나다.

---

[Home](Home) · ◀ [질의어 생성](query-building) · [경찰청 습득물 조회 API](police-lostfound-api) ▶

이 페이지는 저장소의 [`docs/dify-workflows.md`](https://github.com/YuSoeun/heojeonhande/blob/main/docs/dify-workflows.md) 에서 생성된다.
위키에서 직접 고치면 다음 동기화에 덮어써지므로 저장소 쪽을 고친다.