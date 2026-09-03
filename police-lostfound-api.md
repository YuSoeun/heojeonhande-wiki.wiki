# 경찰청 습득물 조회 API

[Home](Home) · ◀ [Dify Workflow 3종](dify-workflows) · [doplin 하네스](doplin-harness) ▶

> [!TIP]
> 조회는 로그인이 필요한 옛 lost112 화면 대신 공공데이터포털 오픈 API 로 한다.
> 오퍼레이션 이름을 틀리면 0건이 아니라 별도 오류 코드로 온다.
> 분류·지역·기간 조회를 먼저 하고 0건이면 물품명 조회를 한 번 더 본다.


어제 홍대입구역에서 갈색 안경을 잃어버린 사람의 물건은 경찰청 습득물 시스템에
등록된다. 지하철 유실물센터에 맡겨진 것도, 공항이나 쇼핑몰에서 주운 것도 같은
곳으로 모인다. 이 문서는 그 시스템을 코드가 어떻게 부르는지 적는다.

**조회는 공공데이터포털 오픈 API 로 한다.** 옛 lost112 웹 화면은 2026년 1월
26일부터 경찰민원24로 통합됐고 로그인을 요구해서 프로그램이 부를 수 없다.
오픈 API 는 인증키만 있으면 되고 XML 로 응답한다.

- 어댑터가 어디에 끼는지는 [아키텍처](architecture)의 포트와 어댑터 절에 있다.
- 결과 상태(`found`/`none`/`failed`)와 타임아웃 예산은 [실패 처리](failure-modes)에 있다.
- 색상어 하나를 키워드로 넣는 이유는 [질의어 생성](query-building)에 있다.

## 두 서비스

<details>
<summary>두 서비스 펼치기</summary>


경찰청은 습득물 조회를 두 서비스로 나눠 제공한다. 보관 주체가 다르다.

| 서비스 | data.go.kr | 보관 주체 | 개발계정 | 상태 |
| --- | --- | --- | --- | --- |
| 포털기관 습득물정보 조회 | [15057670](https://www.data.go.kr/data/15057670/openapi.do) | 지하철·공항·쇼핑몰·놀이공원 등 | 자동승인 | 승인 2026-08-30, 활용기간 ~2028-08-30 |
| 습득물정보 조회 | [15058696](https://www.data.go.kr/data/15058696/openapi.do) | 지구대·파출소·경찰서 | 심의승인 | 승인 2026-09-01, 활용기간 ~2028-09-01 |

**일일 트래픽은 서비스 단위가 아니라 오퍼레이션 단위다.** 포털기관이
오퍼레이션마다 10,000건, 관서가 오퍼레이션마다 100,000건이다. 조회 한 번이
목록 1회에 상세 여러 회를 쓰므로 먼저 닿는 한도는 포털기관 상세 조회 쪽이다.

**둘 다 붙어 있고 동시에 불린다.** 지하철 유실물센터에 맡겨진 물건은 앞
서비스에, 지구대에 접수된 물건은 뒤 서비스에 등록된다. 한쪽만 보면 다른 쪽을
통째로 못 본다. 2026-09-02 에 홍대입구역 검정 지갑으로 돌려 보니 앞이 92건,
뒤가 108건이었다.

레지스트리 검색처 id 는 `police_minwon24`(포털기관)와 `police_station`(관서)이고,
어댑터(`server/src/sources/adapters/police-lostfound.ts`)의 채널 둘에 각각
`channels.ts` 에서 이어진다. 키가 없으면 그 채널의 조회는 `failed` 로 나간다.

서비스 URL 은 각각 아래와 같고 뒤에 오퍼레이션 경로가 붙는다.

```text
포털기관  https://apis.data.go.kr/1320000/LosPtfundInfoInqireService
관서      https://apis.data.go.kr/1320000/LosfundInfoInqireService
```

오퍼레이션 이름도 접두사만 다르고 규칙이 같다.

| 하는 일 | 포털기관 | 관서 |
| --- | --- | --- |
| 분류·지역·기간 목록 | `getPtLosfundInfoAccToClAreaPd` | `getLosfundInfoAccToClAreaPd` |
| 물품명·보관장소 목록 | `getPtLosfundInfoAccTpNmCstdyPlace` | `getLosfundInfoAccTpNmCstdyPlace` |
| 상세 | `getPtLosfundDetailInfo` | `getLosfundDetailInfo` |

**틀린 오퍼레이션 이름은 0건이 아니라 `NO_OPENAPI_SERVICE_ERROR` 로 온다.**
관서 쪽 물품명 조회를 `getLosfundInfoAccToPClNmCstdyPlace` 로 적어 뒀었는데
그런 오퍼레이션은 없다. 키가 없어 부를 수 없는 동안에는 드러나지 않다가
승인 후 첫 호출에서 나왔다.

</details>

## 조회 전략

<details>
<summary>조회 전략 펼치기</summary>


**분류·지역·기간 조회를 먼저 하고, 0건이면 물품명 조회를 한 번 더 본다.**

두 서비스 모두 오퍼레이션이 넷이다. 우리가 쓰는 것은 둘과 상세 하나다.
이름은 포털기관 쪽으로 적었고, 관서 쪽은 위 대응표를 따른다.

| 오퍼레이션 | 하는 일 | 우리 쓰임 |
| --- | --- | --- |
| `getPtLosfundInfoAccToClAreaPd` | 분류·지역·기간으로 목록 조회 | 1차 조회 |
| `getPtLosfundInfoAccTpNmCstdyPlace` | 물품명·보관장소로 목록 조회 | 1차가 0건일 때 폴백 |
| `getPtLosfundDetailInfo` | 관리ID + 습득순번으로 상세 조회 | 상위 후보 보강 |
| `getPtLosfundInfoAccToLc` | 현재 위치 기준 조회 | 안 씀. 아래 참고 |

**위치 기준 조회는 부를 수는 있는데 위치가 안 걸린다.** 포털기관 쪽은 활용신청에
들어 있어서 승인된 키로 `resultCode 00` 이 온다. 그런데 좌표를 어떤 이름으로
넣어도 `totalCount` 가 전국 1,750,950건 그대로다. `LAT`/`LOT`, `LAT`/`LNG`,
`POS_X`/`POS_Y`, `X`/`Y`, `RADIUS`, `N_FD_LCT_CD` 를 넣어 봤고 전부 무시된다
(2026-09-02). 맞는 파라미터 이름은 활용가이드 hwp 에 있을 텐데 확인하지 못했다.

이 오퍼레이션의 응답에만 `addr`(습득 장소 주소)이 온다. 목록 조회에는 없는
필드다. 위치 필터를 못 걸어 지금은 쓸 자리가 없다.

관서 서비스에는 이 오퍼레이션이 아예 없다. 활용신청 상세기능이 셋뿐이라
(`AccToClAreaPd`, `AccTpNmCstdyPlace`, `DetailInfo`) 부르면
`SERVICE_KEY_IS_NOT_REGISTERED_ERROR` 가 온다. 키 문제가 아니라 신청 범위
문제다. 필요해지면 변경신청으로 상세기능을 추가한다.

1차 조회에는 서버측 날짜창이 있어 범위가 좁다. 폴백으로 쓰는 물품명 조회에는
날짜 파라미터가 없어서, `PRDT_NM=갈색` 이면 2023년 건까지 3만여 건이 온다.
그래서 폴백 응답은 어댑터가 `fdYmd` 를 날짜창으로 한 번 더 거른다.

색은 두 오퍼레이션 모두 서버측에서 못 거른다(아래 참고). 어댑터가 응답을
받은 뒤 `clrNm` 과 게시제목에서 색상어를 찾아 남긴다. `갈색` 은 `브라운(갈)`
같은 표기에 걸리도록 `색` 을 뗀 형태로도 본다.

</details>

## 서버측 필터

<details>
<summary>서버측 필터 펼치기</summary>


**날짜와 분류, 지역은 서버가 걸러 주고 색은 안 걸러 준다.** 2026년 8월 30일에
파라미터를 하나씩 넣어 `totalCount` 변화를 봤다.

| 파라미터 | 동작 | 확인 |
| --- | --- | --- |
| `START_YMD` / `END_YMD` | 습득일자 범위. `YYYYMMDD` | 됨 |
| `PRDT_CL_CD_01` / `PRDT_CL_CD_02` | 물품 대분류 / 소분류 | 됨 |
| `N_FD_LCT_CD` | 습득지역 | 됨 |
| `CLR_CD` | 색상코드 | **안 됨.** 넣어도 `totalCount` 가 안 변한다 |

틀린 코드를 넣으면 0건이 아니라 그냥 무시된다. "코드가 틀려 0건인데 없다고
읽는다" 는 우려는 이 서비스에서는 일어나지 않는다.

### 한 번에 받는 건수

**`numOfRows` 상한은 100이 아니다.** 200을 주면 지갑 167건이 전부 온다.
처음에 100으로 두고 "필터를 걸면 창 하나에 100건을 넘는 일이 드물다" 고 적었는데
틀렸다. 분류를 걸어도 지갑이 서울 3일치로 167건이다.

행을 늘리는 비용은 작다(2026-09-01 실측).

| numOfRows | 대상 | 응답 시간 | 크기 |
| --- | --- | --- | --- |
| 100 | 지갑 167건 | 1.78초 | 47KB |
| 1000 | 지갑 167건 | 1.99초 | 78KB |
| 100 | 기타물품 762건 | 1.61초 | 46KB |
| 800 | 기타물품 762건 | 2.42초 | 353KB |

채널 예산 8초, 전체 예산 12초 안이다. 그래서 `ROWS` 를 1000으로 둔다.

그래도 `totalCount` 가 그보다 크면 못 본 항목이 남는다. 어댑터가 그 수를 세어
`coverageNote` 에 싣는다. 결과가 있을 때도 붙인다. 카드가 나왔다고 다 본 것이
아니고, 못 본 자리에 사용자가 찾는 물건이 있을 수 있다.

### 확인한 코드값

대분류(`PRDT_CL_CD_01`)는 결과의 `prdtClNm` 접두사로 라벨을 붙였다.

| 코드 | 분류 | 코드 | 분류 |
| --- | --- | --- | --- |
| PRA000 | 가방 | PRL000 | 현금 |
| PRB000 | 도서용품 | PRM000 | 유가증권 |
| PRC000 | 서류 | PRN000 | 증명서 |
| PRD000 | 산업용품 | PRO000 | 귀금속 |
| PRE000 | 스포츠용품 | PRP000 | 카드 |
| PRF000 | 자동차 | PRQ000 | 쇼핑백 |
| PRG000 | 전자기기 | PRR000 | 악기 |
| PRH000 | 지갑 | PRX000 | 유류품 |
| PRI000 | 컴퓨터 | PRY000 | 무주물 |
| PRJ000 | 휴대폰 | PRZ000 | 기타물품 |
| PRK000 | 의류 | | |

안경과 선글라스는 기타물품(`PRZ000`) 아래에 있다. `PRZ700` 이 안경,
`PRZ600` 이 선글라스, `PRZ100` 이 나머지 기타다. `seoul.yaml` 의 검색처
둘이 각각 `queryFields.categoryMap` 으로 이 값을 들고, `plan.ts` 가 질의어에
넣는다.

**코드표는 두 서비스가 같다.** 2026-09-02 에 관서 서비스에 대분류를 하나씩
넣어 `totalCount` 변화를 봤다. 서울 3일치 800건이 지갑 269건, 카드 154건,
휴대폰 71건, 전자기기 53건, 기타물품 44건, 가방 32건, 의류 16건, 컴퓨터
3건으로 줄었고, 안경(`PRZ700`)과 선글라스(`PRZ600`)도 각각 3건으로 걸렸다.
`CLR_CD` 가 무시되는 것도 같다.

소분류는 이 셋뿐이다. `PRZ200` 부터 `PRZ500`, `PRZ800`, `PRZ900` 은 전부
0건이었다(2026-09-01). 문서에 없던 대분류 `PRS000` 부터 `PRW000` 도 0건이라
위 표가 대분류 전체다.

### 통제 어휘와의 대응

`extraction/vocabulary.ts` 의 `ITEM_CATEGORIES` 열 개를 대분류에 붙였다.
확인한 것 칸은 2026-08-30 부터 09-01 사이 서울(`LCA000`) 등록분이다.

| 통제 어휘 | 코드 | 확인한 것 |
| --- | --- | --- |
| `wallet` | `PRH000` 지갑 | 167건 |
| `bag` | `PRA000` 가방 | 등록명에 '가방' 54건 |
| `phone` | `PRJ000` 휴대폰 | 27건 |
| `card` | `PRP000` 카드 | 178건 |
| `earphones` | `PRG000` 전자기기 | 등록명에 '이어폰' 83건. 기타물품에는 7건뿐 |
| `laptop` | `PRI000` 컴퓨터 | 2건 |
| `clothing` | `PRK000` 의류 | 127건 |
| `glasses` | `PRZ000` / `PRZ700` | 폴백으로 선글라스도 본다 |
| `keys` | `PRZ000` 기타물품 | 전용 소분류 없음. 안에 '열쇠' 3건 |
| `umbrella` | `PRZ000` 기타물품 | 전용 소분류 없음. 안에 '우산' 482건 |

**빠진 어휘가 있으면 그 물건의 조회에 분류 필터가 안 걸린다.** `buildQuery` 가
`query.category` 를 비워 두고 어댑터가 `PRDT_CL_CD_01` 을 안 보낸다. 에러가 안
나고 결과도 나오므로 화면만 보면 모른다. 지갑이 실제로 그랬다. 필터 없이 서울
전체 1,738건이 대상이었고, `PRH000` 을 걸면 167건이다. `seoul.test.ts` 가 어휘를
다 덮는지 검사한다.

열쇠와 우산은 대분류를 걸어도 762건까지만 줄어 효과가 작다. 그래도 안 거는
것보다는 절반 아래다.

지역(`N_FD_LCT_CD`)은 `depPlace` 로 라벨을 붙였다. 이 서비스가 쓰는 값은
서울 `LCA000` 하나다. 나머지는 참고로만 둔다.

| 코드 | 지역 | 코드 | 지역 |
| --- | --- | --- | --- |
| LCA000 | 서울 | LCO000 | 충북 |
| LCG000 | 광주 | LCT000 | 부산 |
| LCH000 | 강원 | LCU000 | 울산 |
| LCI000 | 경기 | LCV000 | 인천 |
| LCK000 | 경북 | | |
| LCN000 | 충남 | | |

조회 당시 습득 건수가 0이라 라벨을 못 붙인 코드가 있다(LCB, LCC, LCD, LCE,
LCL, LCJ, LCM, LCP, LCR, LCS, LCW 등). 대구·대전·전남·제주가 여기 섞여
있을 텐데 확인하지 못했다.

</details>

## 응답 형태

<details>
<summary>응답 형태 펼치기</summary>


**XML 로만 온다.** `_type=json` 을 붙여도 무시하고 `content-type` 은
`application/xml` 이다. 그래서 `official-search.ts` 의 `call()` 이 JSON 이
아니면 본문 문자열을 그대로 넘기고, 채널이 정규식으로 파싱한다. 런타임
의존성을 늘리지 않으려고 XML 파서는 안 쓴다.

목록 응답 봉투는 아래와 같다.

```xml
<response>
  <header><resultCode>00</resultCode><resultMsg>NORMAL SERVICE.</resultMsg></header>
  <body>
    <numOfRows>100</numOfRows><pageNo>1</pageNo><totalCount>484</totalCount>
    <items>
      <item>
        <atcId>V0007664L08290004</atcId><fdSn>1</fdSn>
        <prdtClNm>기타물품 &gt; 안경</prdtClNm><clrNm>브라운(갈)</clrNm>
        <fdPrdtNm>안경</fdPrdtNm><fdSbjt>안경(브라운(갈)색)을 습득하여 보관하고 있습니다.</fdSbjt>
        <fdFilePathImg>https://minwon24.police.go.kr/lost112/find/getOpenapiAttachFileImage/…</fdFilePathImg>
        <depPlace>CGV(청담씨네시티)</depPlace><fdYmd>2026-08-29</fdYmd><rnum>1</rnum>
      </item>
    </items>
  </body>
</response>
```

읽을 때 챙긴 점 몇 가지다.

- `clrNm` 은 목록에 채워져 온다. 옵션 항목이라 등록자가 비우기도 하는데,
  그때는 상세의 `uniq` 자유텍스트에서 `[안경(브라운(갈)색)]` 꼴을 찾아 건진다.
- `depPlace` 는 코드가 아니라 사람이 읽는 기관명이다. `수서역(에스알고속철도)`,
  `동작유실물센터(9호선 1단계)` 처럼 온다. 조회를 넘긴 채널이 이 표기로 자기
  것을 알아본다.
- `fdYmd` 는 응답에서 `YYYY-MM-DD` 다. 요청 파라미터 `START_YMD` 는 `YYYYMMDD` 라
  형식이 다르다.
- 상세 응답은 `<body><items><item>` 로 목록과 같은 래핑이다. 상세에는 `clrNm`
  대신 `fdPlace`, `orgNm`, `tel`, `csteSteNm`, `uniq` 가 온다. **두 서비스가
  같다.** 관서 서비스는 상세에도 `clrNm` 이 올 것으로 보고 어댑터에 설정 칸을
  하나 뒀었는데, 2026-09-02 실측에서 오지 않아 칸을 없앴다.
- 관리ID 만으로는 상세를 못 받는다. `ATC_ID` 와 `FD_SN`(습득순번)을 함께
  넘겨야 한다. 그래서 `externalId` 를 `관리ID:습득순번` 으로 합쳐 둔다.

인증키가 안 맞으면 HTTP 403 에 다른 봉투가 온다. `call()` 이 `!response.ok`
로 잡아 `failed` 로 보낸다.

```xml
<OpenAPI_ServiceResponse>
  <cmmMsgHeader>
    <errMsg>SERVICE_KEY_IS_NOT_REGISTERED_ERROR</errMsg>
    <returnAuthMsg>등록되지 않은 서비스키</returnAuthMsg>
    <returnReasonCode>30</returnReasonCode>
  </cmmMsgHeader>
</OpenAPI_ServiceResponse>
```

</details>

## 인증키


키는 `server/.env` 에 둔다. `.gitignore` 로 빠지고, `server/src/api/server.ts`
가 뜰 때 `process.loadEnvFile` 로 읽는다. 배포 환경에는 파일이 없고 플랫폼이
환경변수를 직접 준다.

```text
POLICE_PORTAL_LOSTFOUND_SERVICE_KEY=<일반 인증키(디코딩된 값)>
POLICE_STATION_LOSTFOUND_SERVICE_KEY=<위와 같은 값>
```

**인증키는 서비스별이 아니라 계정별이다.** 서비스 상세 페이지마다 인증키가
따로 보여서 서비스마다 다른 키인 줄 알기 쉬운데, 두 페이지의 값이 문자 그대로
같다(2026-09-02 대조). 활용신청이 승인되면 그 계정의 키로 그 서비스가 열린다.
환경변수를 둘로 나눠 둔 것은 한쪽 활용기간이 끝났을 때 그 채널만 끄기 위해서다.

포털 화면에 보이는 값은 인코딩본이다. `%2B` 와 `%3D%3D` 가 그대로 들어 있어
그 문자열을 `.env` 에 넣으면 이중 인코딩된다.

포털에서 주는 인증키는 인코딩본과 디코딩본 두 가지다. 디코딩본을 넣고 코드가
`URLSearchParams` 로 인코딩한다. 발급은 data.go.kr 로그인 후 서비스 상세
페이지의 활용신청에서 한다. 승인 여부와 활용기간, 신청한 상세기능 목록은
마이페이지의 [활용신청 현황](https://www.data.go.kr/iim/api/selectAcountList.do)에서
본다. 목록의 항목을 열면 End Point 와 오퍼레이션 경로, 오퍼레이션별 일일
트래픽, 활용가이드 hwp 내려받기가 함께 있다.

## 관측한 응답 시간

<details>
<summary>관측한 응답 시간 펼치기</summary>


2026년 8월 30일에 각 오퍼레이션을 20번씩 불렀다. 이 값으로
`server/src/sources/budget.ts` 와 [실패 처리](failure-modes)의 예산을
맞췄다.

| 호출 | median | p90 | p95 |
| --- | --- | --- | --- |
| 목록 조회 (분류·지역·기간 필터) | 1.33초 | 1.37초 | 1.40초 |
| 목록 조회 (필터 없이 1,000건) | 1.85초 | 1.98초 | 1.98초 |
| 목록 조회 (0건) | 2.26초 | 2.34초 | 2.34초 |
| 상세 조회 | 48ms | 111ms | 175ms |

빈 결과가 가장 느리다. 조기 종료 없이 전 구간을 훑는 것으로 보인다. 채널
하나가 목록 1회 + 폴백 1회 + 상위 후보 상세까지 하면 worst 약 4초라,
`police_minwon24` 에는 `timeoutMs: 8000` 을 개별로 줬다.

### 관서 서비스는 두 배 넘게 느리다

2026년 9월 2일에 관서 서비스를 같은 조건으로 세 번씩 불렀다. n 이 3이라 위
표만큼 촘촘하지 않다.

| 호출 | 관서 | 포털기관(같은 조건) |
| --- | --- | --- |
| 목록 조회 (분류·지역·기간 필터) | 3.44~3.61초 | 1.33초 median |
| 목록 조회 (지역만, 필터 없이) | 3.89~4.05초 | 1.85초 median |
| 물품명 폴백 (`갈색`, 1,000건) | 1.48~1.54초 | |
| 상세 조회 | 0.10~0.16초 | 48ms median |

목록 1회에 폴백과 상세를 얹어도 6초 안이라 `police_station` 에는
`timeoutMs: 10000` 을 줬다. 전체 예산 12초는 그대로다. 두 채널이 동시에
불려 시간이 더해지지 않아서다. 실제로 두 채널을 함께 돌린 `/search` 응답이
3.8초(둘 다 1차에서 걸림), 폴백까지 간 경우가 5.4초였다.

</details>

## 아직 정하지 못한 것


- 폴백 조회의 전국 범위. 물품명 조회에는 지역 파라미터가 없어 두 채널 모두
  1차가 0건이면 전국 등록분을 받는다. 어댑터가 날짜창으로만 거르므로 서울에서
  잃어버린 물건에 인천·목포 습득분이 섞여 나온다. 지역까지 거를지는 정하지
  못했다.
- 라벨을 못 붙인 지역 코드. 대구·대전·전남·제주가 어느 코드인지.
- 열쇠와 우산의 전용 소분류. `PRZ000` 아래에 없어 기타물품 전체를 본다.
  기타물품 762건 중 우산이 482건이라 우산은 사실상 안 좁혀진다.
- 페이지네이션. `numOfRows: 1000` 한 장만 받는다. 넘치면 어댑터가 못 본 수를
  세어 `coverageNote` 로 알린다. `pageNo` 순회는 그것으로 부족해지면 붙인다.

---

[Home](Home) · ◀ [Dify Workflow 3종](dify-workflows) · [doplin 하네스](doplin-harness) ▶

이 페이지는 저장소의 [`docs/police-lostfound-api.md`](https://github.com/YuSoeun/heojeonhande/blob/main/docs/police-lostfound-api.md) 에서 생성된다.
위키에서 직접 고치면 다음 동기화에 덮어써지므로 저장소 쪽을 고친다.