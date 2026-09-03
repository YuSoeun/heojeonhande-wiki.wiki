# 허전한데?

홍대입구역에서 물건을 잃어버린 사람은 서울교통공사, 공항철도, 경의중앙선의
분실물 채널을 각각 확인해야 하고 경찰청 습득물 조회까지 더하면 네 곳이다.
「허전한데?」는 그 네 곳을 한 번의 대화로 대신 도는 서비스다.

> [!TIP]
> 처음이면 [아키텍처](architecture) 부터 읽는다. 이후 순서는 아래 목록과 왼쪽 사이드바 순서를 따라간다.

이 위키는 설계 문서를 모아 둔 곳이다. 정본은 코드 저장소의
[`docs/`](https://github.com/YuSoeun/heojeonhande/tree/main/docs) 이고, 이 페이지들은 거기서 생성된다.

코드 저장소는 아직 비공개다. 아래 소스 링크는 권한이 있어야 열린다.

## 설계

- [아키텍처](architecture) 시스템 구조, 처리 파이프라인, 포트와 어댑터, 폴더 구조
- [데이터 모델](data-model) 레지스트리 그래프 스키마와 순회 쿼리
- [실패 처리](failure-modes) 부분 실패, 결과 상태, 타임아웃 예산
- [질의어 생성](query-building) 이미지와 대화 정보의 채널별 검색어 변환

## 연동

- [Dify Workflow 3종](dify-workflows) 장소 분류, 정보 추출, 응답 포맷의 입출력 계약과 도구 연결
- [경찰청 습득물 조회 API](police-lostfound-api) 오픈 API 오퍼레이션, 코드값, 인증키, 응답 형태

## 작업 기록

- [doplin 하네스](doplin-harness) 전용 평가와 회귀 도구의 4단 구성
- [작업 기록 2026-09-02](work-log-2026-09-02) Vercel 배포, ngrok 고정 도메인, 경찰청 조회 분류 필터
- [작업 기록 2026-09-01](work-log-2026-09-01) Dify Workflow 3종과 오케스트레이션 Chatflow
- [작업 기록 2026-08-30](work-log-2026-08-30) 경찰청 어댑터를 공공데이터포털 오픈 API 로 이전
- [작업 기록 2026-08-26](work-log-2026-08-26) 채팅 화면에 문장을 넣고 보내면 정해진 문구만 돌아왔다. 검색처 조회도 결과 카드도 아직 화면에 붙지 않은 …

## 코드

- [저장소](https://github.com/YuSoeun/heojeonhande)
- [README](https://github.com/YuSoeun/heojeonhande/blob/main/README.md) 문제 정의, 기술 선택, 처리 흐름
