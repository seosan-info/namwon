# 남원시 생활정보 — `namwon`

전북특별자치도 남원시(1읍 15면 7행정동) 생활정보를 한 장에 모은 정적 사이트입니다.
`seosan-info` 지역 생활정보 사이트 공통 구조(9개 탭 · 2026-12-12 슬림화 UI)를 그대로 따릅니다.

- 주소(개통 후): `https://seosan-info.github.io/namwon/`
- 상단 허브: `/jeonbuk/?me=1` (전북 통합생활정보)
- 맨 위 띠배너: `https://seosan-info.github.io/hotdeal/` (`data-hotdeal-topbar="1"`, 모바일 41px · PC 40px)

## 탭과 수록량 (2026-12-12 기준)

| 탭 | 수량 | 출처 |
|---|---|---|
| 🏥 병의원·약국 | 191곳 (약국 43 · 보건기관 42 · 내과·가정의학과 20 · 치과 20 · 정형외과·외과 18 · 한의원·한방 16 · 피부과·비뇨기과·신경과 11 · 병원·요양병원 7 · 소아청소년과 4 · 안과·기타 4 · 이비인후과 4 · 산부인과 2) | 카카오맵 남원시 전수(시 전체 + 23개 읍·면·동 교차) + 건강보험심사평가원·E-Gen 진료과목·진료시간 교차(카카오 panel3) |
| 🛒 마트·편의 | 186곳 (동네마트·식자재 86 · 편의점 66 · 대형마트·슈퍼 24 · 전통시장 6 · 생활·편의 4) | 카카오맵 + 5일장 실확인(춘향골 공설시장 4·9일 · 인월시장 3·8일 · 운봉전통시장 1·6일) |
| 💪 운동·체육 | 95곳 (골프 35 · 헬스·PT 19 · 태권도·무예 16 · 공공체육·수영 15 · 요가·필라테스 10) | 카카오맵 |
| 🛝 놀이터·키즈 | 29곳 (근린공원·놀이터 26 · 키즈카페 3) | 카카오맵 |
| 🚗 나들이 | 530곳 (1시간 318 · 1~2시간 206 · 2~3시간 6) | 카카오맵 여행 카테고리 + OSRM 실제 도로 소요시간(남원시청 출발, ×1.03 보정) · 광한루원·춘향테마파크·만인의총·혼불문학관·남원시천문과학관(항공우주천문대)·국립민속국악원·뱀사골·바래봉 포함 |
| 🎉 축제·공연 | 14건 (축제·행사 5 · 공연 5 · 전시 4) | 남원시 문화관광·춘향문화예술회관·국립민속국악원·전북문화포털 공식 공지(2026-12-12~2027-02-28 창) |
| 🎁 내주변할인 | 44개 브랜드 · 78개 지점 | 브랜드 공식 2026년 12월 이벤트 + 카카오맵 남원 매장 실측 |
| 🚌 버스노선표 | 141개 노선 · 정류장 1,104곳 | 국토교통부 TAGO(남원시 `35050`) 노선 204건·정류장 목록. **노선별 경유 순서는 TAGO 일일 요청 한도로 미수록**(노선도 모달에서 실시간 조회) |
| 🔥 실시간핫딜 | 12카드 | `hotdeal/deals.json` 실시간 연동, 인피드 `litt.ly/coupanghalin` 유지 |

## 파일

- `index.html` — 빌드 산출물(데이터 내장, 약 0.5MB)
- `data-clinic.js` — 병의원·약국 분리 데이터(`window.NAMWON_CLINIC`, 191곳)
- `routes.json` — 노선 141개 기점·종점(정류장 순서는 TAGO 한도 회복 후 `python3 build/bus_stops.py && python3 build/routes_build.py`로 채움)
- `guide/` — 주제별·읍·면·동 정적 SEO 페이지 32개(동네 23곳), `sitemap.xml`, `robots.txt`
- `banner.jpg`(1600×759) · `og.jpg`(1200×630) — 광한루원·지리산 수채화

## 데이터 갱신 방법

`/workspace/nw/build/` 의 수집·조립 스크립트를 씁니다.

```
python3 build/clinic_harvest.py    # 카카오맵 병의원·약국 (시 전체 + 읍·면·동별)
python3 build/panel_fetch.py       # 진료과목·진료시간(심평원·E-Gen)
python3 build/cat_harvest.py mart big,small,market,cvs,life
python3 build/cat_harvest.py fit public,gym,yoga,golf,martial
python3 build/cat_harvest.py park play,kids
python3 build/tago_fetch.py        # TAGO 노선·정류장 목록(35050)
python3 build/tour_harvest.py      # 나들이 후보(3시간 권역)
python3 build/kids_build.py        # OSRM 실제 소요시간 → kids_selected.json
python3 build/kids_curate.py       # 대표 명소 손수 확인분 → kids_curated.json
python3 build/bus_stops.py         # 노선별 경유 정류장 → raw/nw_stops
python3 build/routes_build.py      # → routes.json
python3 build/events_build.py      # 축제·공연·전시 → events_final.json
python3 build/clinic_build2.py     # → data-clinic.js
python3 build/data_build.py        # → index.html
python3 tools/gen_guide.py         # → guide/, sitemap.xml
```

## 확인 사항

- 개인 휴대전화(`010`) 번호는 수집 단계에서 지웁니다(화면·검색·가이드 0건).
- 위치 스샷 팝업 3탭(삼성 인터넷·갤럭시 크롬·아이폰 사파리)은 카드의 `📍 가까운순` 칩을 눌러 뜨게 했고, 푸터 제보 폼은 `남원시` 프리필입니다.
- `무료주차` 필터·태그·문구는 쓰지 않습니다(0건).
- 상단 할인정보 링크는 쿠팡 파트너스 활동의 일환으로 수수료를 받을 수 있다는 문구를 표시합니다.
