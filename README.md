# SPYI 분배 트래커

SPYI(NEOS S&P 500 High Income ETF) 월 분배 이력, 연간 분배·성장률, 원화 환산, 구성종목(옵션 비중 따로), 국내상장 S&P500 커버드콜 ETF 3종 비교, SPYI·JEPI·JEPQ·SPY·QQQ·SCHD 총수익 비교를 한 페이지로 보여 줍니다.
GitHub Actions가 매일 새 데이터를 확인해 자동으로 갱신합니다. 구조·화면은 `jepi-tracker`(원형 `schd-tracker`)와 같습니다.

SPYI는 S&P500 주식에 SPX 지수 콜옵션 스프레드(콜 매도 + 더 먼 가격 콜 매수)를 얹는 NEOS 상품입니다. JEPI의 ELN 줄 자리에 `옵션` 줄이 들어가고, 옵션 비중은 매도 포지션이라 음수로 나옵니다.

## 폴더 구조

| 경로 | 내용 |
|---|---|
| `index.html` | 트래커 화면. `data/*.json`을 읽어서 그립니다 |
| `data/dividends.json` | SPYI 분배 (배당락일·기준일·지급일·금액·배당락일 종가·지급일 환율·출처). 2022-09 첫 분배부터 전체 51건 |
| `data/holdings.json` | 구성종목 전체 목록(주식·옵션·현금). `asOf` = NEOS 공시 기준일 |
| `data/holdings_monthly.json` | 월별 비중 기록: 매월 첫 NEOS 공식 파일(2026-11부터, `basis: official`) + SEC N-PORT 분기말 공시(2022-08~, `basis: nport`, `accession` = 공시 번호). 한 달 = 한 줄, 옵션 합계(`option`)·옵션 개수(`optionCount`) 포함 |
| `data/sector_map.json` | 종목의 섹터 보충표 `map`: 기호 → [섹터, 출처(wikipedia-sp500 / sec-sic:번호)]. NEOS 공식 파일에는 섹터 열이 없어 모든 종목이 이 표를 씁니다 |
| `data/kr_etf.json` | 국내 S&P500 커버드콜 ETF 3종 분배 이력, 총보수, 실부담비용 |
| `data/prices.json` | SPYI 일별 종가·수정주가 (2022-08-30 첫 거래일 이후 전체, 1066행) |
| `data/tr_compare.json` | 배당 재투자 총수익(TR) 비교 차트용: SPYI·JEPI·JEPQ·QQQ·SCHD·SPY 일별 지수 (2022-08-30 = 100) |
| `data/meta.json` | 갱신일, 한글 종목명·섹터명, 원천징수율, 보수(`spyi_fee`), 공식 수익률(`official`), 분배 일정(`schedule`) |
| `downloads/spyi_dividend_tracker.xlsx` | 엑셀 마스터 (데이터가 바뀔 때마다 자동 생성) |
| `scripts/update.py` | 데이터 수집·검증 (`python scripts/update.py --selftest`로 자체 점검) |
| `scripts/holdings_lib.py` | 구성종목 공통 처리 (NEOS 보유종목 CSV 해석·SEC N-PORT XML 해석(`parse_nport`)·월별 기록) |
| `scripts/build_xlsx.py` | 엑셀 생성 |
| `scripts/tr_compare.py` | TR 비교 수집·요약 계산 (아래 「TR 비교 파일이 다른 점」 참고) |
| `.github/workflows/update.yml` | 매일 한국시간 08:30 자동 실행 |

## 출처와 접속 방법 (2026-11-28 실측)

| 자료 | 출처 (우선순위 순) | 접속 방법 | 실측 결과 |
|---|---|---|---|
| 분배 (기준 표) | NEOS 공식 페이지 `https://neosfunds.com/spyi/` 안의 분배 이력 표 | 일반 `requests` (브라우저 UA) | 성공. 2022-09-21 ~ 2026-11-18 51행(금액 4자리). 미래 행(2026-12-16)은 금액이 비어 있어 다음 분배 일정으로 씀 |
| 〃 교차 확인 | stockanalysis 분배 API `api/symbol/e/spyi/dividend` | 일반 `requests` | 성공. 51행, 소수 5자리(가끔 3자리 표기) |
| 〃 예비 | wisesheets `etf/SPYI/dividends` (페이지 안 JSON) | 일반 `requests` | 성공. 51행 |
| Nasdaq.com 분배 API | `api.nasdaq.com/api/quote/SPYI/dividends` | — | **실패.** "Non-Nasdaq symbols is not available" (NYSE Arca 상장) → 분배에는 못 씀 |
| JPMorgan 상품 데이터·보유종목 엑셀·분배 일정 PDF | — | — | **해당 없음.** SPYI는 JPMorgan 상품이 아니라 JEPI·JEPQ용 자료를 쓸 수 없음 |
| 주가·수정주가 | Yahoo Finance(`yfinance`) → 막히면 Nasdaq.com 일별 시세(`api.nasdaq.com/api/quote/SPYI/historical`, 2022-08-29부터)로 종가를 받고 분배 재투자를 직접 계산 | `yfinance` / `requests` | 성공. 이 PC에서는 사용자 폴더 경로의 한글 때문에 `yfinance` 인증서 오류가 나서 certifi 인증서를 영문 경로로 복사해 쓰고 받음(아래 「이 PC에서만 필요한 우회」). GitHub 서버에서는 문제 없음 |
| 구성종목 | NEOS 공식 보유종목 CSV `neosfunds.com/wp-admin/admin-ajax.php?action=download_holdings_csv&ticker=SPYI` | 일반 `requests` | 성공. 주식 502 + 옵션 2 + 현금. 파일 기준일이 11/30/2026으로 오늘(11-28)보다 늦지만 그대로 기록. **매도 콜 2건만 있고 매수 레그는 없음**, 섹터 열 없음 |
| 과거 분기말 구성종목 | SEC EDGAR Form N-PORT (CIK 1848758, 시리즈 S000077194, CUSIP 78433H303). 목록은 `efts.sec.gov/LATEST/search-index`(NPORT-P·NPORT-P/A 따로 조회, 같은 분기는 가장 늦게 낸 정정본), 본문은 `Archives/edgar/data/1848758/<공시번호>/primary_doc.xml`. 티커는 OpenFIGI(키 없이) ISIN 조회 | `requests`, 연락처가 든 User-Agent(`update.py`의 `SEC_UA`, SEC 규칙), 요청 사이 0.2초 | 성공. 18개 분기말(2022-08 ~) 기록. 분기말만 공개, 약 60일 뒤 |
| 섹터 | 위키백과 S&P 500 표(GICS) → 상장폐지·인수 종목은 SEC EDGAR 업종코드(SIC) | `requests` | 성공. 못 찾은 종목은 '섹터 미확인' |
| 공식 수익률·NAV·순자산·보수 | NEOS 공식 페이지(30일 SEC·12개월 롤링 분배수익률·분배수익률·NAV·순자산·보수) | 일반 `requests` | 성공 |
| 분배 일정 | NEOS 분배 표의 금액 빈 예정 줄 | 일반 `requests` | 성공. 연간 PDF 일정표는 없음. 다음 분배는 2026-12-16(기준일 같음)·지급 12-18 |
| 지급일 환율 | 하나은행 매매기준율(다음금융) | 일반 `requests` | 성공. 지급일이 지나야 채워짐 |
| 국내 ETF 분배금 | FunETF 분배 이력 API(1차) → 네이버 증권 분배금·시세(2차) | 일반 `requests` | FunETF는 이 PC에서만 열림, GitHub 러너 IP는 403(2026-11-30) → 러너에서는 네이버 증권으로 수집 |
| 국내 ETF 실부담비용 | 금융투자협회 전자공시 '펀드별 보수비용비교' | 일반 `requests` (XML 서비스) | **2026-11-28 실패**(XML 해석 오류 "undefined entity"). 기존 값(2026-10-30 기준) 유지. 다음 실행에서 다시 시도 |

## 자동 갱신 규칙

- **SPYI 분배**: NEOS 공식 표를 기준으로 하고 stockanalysis(막히면 wisesheets)와 대조해 빠진 달을 채웁니다. 새 분배가 직전 대비 ±25% 넘게 다르면 반영하지 않고 이슈로 알림
  - ±25% 근거: 2022-09 첫 분배 이후 월간 변화 50회의 표준편차 3.2%, 최대 +9.7%·-8.9%. 최대 변동의 약 2.5배로 잡아 상장 이후 실제 변동은 모두 통과하고 소수점 밀림·종목 혼동 같은 자료 오류만 거릅니다
  - 기존 기록과 출처 금액은 0.00005달러까지 같은 값으로 봅니다(NEOS 표는 4자리, 다른 출처는 5자리)
  - NEOS 표의 2024-01~05 행은 배당락일과 기준일이 뒤바뀌어 있어(배당락일이 기준일보다 늦음) 두 날짜를 맞바꿔 기록합니다
- **분배 월**: 지급일이 속한 달로 셉니다(배당락일은 매월 중순, 지급은 2일 뒤 정도로 같은 달). 상장 첫해 2022년은 4회, 2023~2025년 각 12회, 2026년 11회(11월까지)
- **배당락일 종가**: Yahoo Finance (배당 미조정 종가). 배당락일이 지나야 채워짐
- **주가 흐름**: 전체 이력을 7일마다(새 분배 반영 시엔 즉시) 통째로 다시 받음
- **TR 비교 차트**: Yahoo Finance 수정주가(Adj Close, 배당 재투자 반영) 6종을 7일마다 받아 `data/tr_compare.json`에 반영. 이미 있는 날짜는 그대로 두고 새 날짜만 덧붙임(Yahoo 소수점이 받을 때마다 조금씩 달라 과거 값이 흔들리지 않게). 못 받으면 기존 값 유지, 마지막 날짜가 14일 이상 오래되면 `확인 필요` 이슈. 화면의 1년·3년·전체 버튼은 그 구간 첫날을 0%로 다시 맞춘 누적 수익률이고, 엑셀 `TR비교` 시트의 수식 값과 같음. 배당 재투자 가정, 세금·환율 미반영
- **지급일 환율**: 하나은행 매매기준율(다음금융). 지급일이 지나야 채워짐
- **구성종목**: 매일 NEOS 공식 보유종목 CSV를 받아 기준일이 새로우면 반영. 공식 파일에는 섹터가 없어 `data/sector_map.json`으로 채웁니다. 구분: 주식 / 옵션(SPX 콜, 기호에 만기·행사가가 붙음) / 현금. 옵션은 **매도 포지션이라 평가액이 음수 → 비중도 음수**로 둡니다(양수로 바꾸거나 100%에 맞추려 억지로 조정하지 않음). 공식 파일을 10일 넘게 못 받으면 `확인 필요` 이슈
- **월별 비중 기록**: 그 달 첫 공식 파일을 `holdings_monthly.json`에 추가(2026-11부터). NEOS는 과거 보유종목 파일을 공개하지 않아 이전 달은 N-PORT 분기말만 있습니다
- **N-PORT 분기말 기록**: 매주 월요일 SEC N-PORT 공시 목록을 확인해 새 분기말을 `basis: nport`로 추가(그 달에 공식 기록이 있으면 건너뜀). 구분: 주식(EC) / 옵션(파생상품 중 옵션) / 현금(STIV). 증권대여 담보 MMF와 옵션이 아닌 파생상품(평가손익만 있음)은 뺌. 옵션은 `valUSD` 부호를 그대로 둡니다(매도 콜은 음수). 비중은 시장가치 ÷ 포함한 줄 합계(100%)로 다시 계산(공시 `pctVal`은 순자산 대비라 합계가 100이 아님). 티커는 OpenFIGI, 섹터는 `sector_map.json`: 위키백과 S&P 500 표의 GICS 섹터 → 상장폐지·인수 종목은 SEC 업종코드(SIC) → 못 찾으면 '섹터 미확인'(현재 분류를 과거 분기에 적용). OpenFIGI에 미국 줄이 없는 옛 ISIN은 `update.py`의 `FIGI_FIX`에 적음. 사이 달은 비워 둡니다(지어내지 않음). 수집에 실패하면 기존 값 유지, 최근 분기말 기록이 170일 넘게 새로워지지 않으면 `확인 필요` 이슈
- **공식 수익률**: 30일 SEC 수익률·12개월 롤링 분배수익률·분배수익률·NAV·순자산을 기준일과 함께 `data/meta.json`의 `official`에 저장. SEC 기준일이 7일 이상 새로워졌을 때만 갱신(매일 커밋 방지). 실패하면 기존 값 유지
- **다음 분배 예정일**: NEOS 분배 표에서 금액이 비어 있는 줄(선언 전)을 `data/meta.json`의 `schedule`에 넣음
- **국내 S&P500 커버드콜 분배금**: FunETF 분배 이력, 막히면 네이버 증권(분배일·금액은 FunETF와 동일, 분배율은 `분배금 ÷ 직전 거래일 종가`로 계산해 새 분배일에만 더함)
- **국내 실부담비용**: 금융투자협회 전자공시 '펀드별 보수비용비교'(총보수+기타비용+매매·중개수수료+판매수수료). 월말 기준·약 한 달 뒤 공개라, 정본은 이 PC의 월별 스냅샷(`실부담비용_YYYY-MM-DD.json`)이고, 매월 `apply_to_trackers.py` 로 `data/kr_etf.json`의 `cost`에 일괄 반영한다. GitHub 러너에서는 KOFIA 접속이 막혀(2026-11-30 확인) update.py 의 라이브 조회는 보조이며, 실패해도 기존 값을 그대로 둔다
- 새 분배가 반영되면 `SPYI 새 분배 반영` 이슈가, 수집 실패가 있으면 `SPYI 자동 갱신 확인 필요` 이슈가 생깁니다 (GitHub 알림 메일로 받음)

## 국내 비교 대상 (기초지수가 S&P500인 커버드콜)

| 코드 | 이름 | 고른 이유 |
|---|---|---|
| 482730 | TIGER 미국S&P500타겟데일리커버드콜 | 기초지수 S&P500 10% Daily Premium Covered Call Index(TR). 매일 옵션 매도, 연 10% 프리미엄 목표. 2024-05 상장으로 가장 오래 비교 가능. 2026-09부터 분배 기준일이 월말 → 월중(14일 무렵) |
| 0005A0 | KODEX 미국S&P500데일리커버드콜OTM | 기초지수 S&P 500 Covered Call 1% OTM Daily Index(TR). 매일 외가격 1% 옵션 매도. 기준일 월말 |
| 0138T0 | RISE 미국S&P500데일리고정커버드콜 | 기초지수 S&P500 10% Daily Fixed Covered Call Index. 매일 일정 비율 옵션 매도. 2025-12 상장, 2026-04부터 기준일 월중 |

제외(기초지수가 S&P500이 아님): ACE 미국500데일리타겟커버드콜(480030, Bloomberg US 500 지수), SOL 미국500타겟데일리커버드콜액티브(494210, KEDI 미국퀄리티500), KODEX 미국S&P500배당귀족커버드콜(276970, 배당귀족 지수), KODEX 미국S&P500변동성확대시커버드콜(0089C0, 변동성이 커질 때만 옵션을 파는 구조라 매달 프리미엄을 받는 SPYI와 성격이 다름 — 필요하면 추가 가능).

SPYI와 국내 3종의 구조 차이: SPYI는 SPX 지수 콜을 스프레드로 운용하고, 국내 3종은 매일 옵션을 판다. 같은 "S&P500 커버드콜"이어도 분배 재원과 상방 제한 방식이 다르니 수익률 비교는 참고용입니다.

## 국내 ETF 12개월 분배율 계산 (화면·엑셀 공통)

12개월 분배율 = 12개월 분배금 합계 ÷ 기준 가격. 회차별 분배율을 더한 값이 아닙니다.

- 기간: 비교 기준일(최신 분배월 말일) 직전 12개월에 분배 기준일이 든 회차 전부
- 기준 가격: 최근 분배 시점 1좌 가격. 국내 ETF는 `최근 분배금 ÷ 그 회차 분배율`로 역산(FunETF는 가격을 따로 주지 않음), SPYI는 최근 배당락일 종가
- 화면은 `index.html`의 국내 비교표, 엑셀은 `국내SPYI형_비교` 시트(기준 가격·12개월 분배율 열)가 같은 식을 씁니다

## SPYI 값에서 주의할 점

- **30일 SEC 수익률 0.48%(2026-10-31 기준)** 는 12개월 롤링 분배수익률 11.84%와 크게 다릅니다. 둘 다 NEOS 공식 페이지에 적힌 값을 그대로 옮긴 것이고, 기준일을 같이 표시합니다. 이상해 보여도 고치지 않았습니다. 확인되면 수정하세요
- **옵션 비중**: N-PORT 분기말 기록은 -0.01%~-5.16%로 들쭉날쭉(2022-08은 상장 첫날이라 0, 최저 2023-11 -5.16%)하고, 2026-11 공식 CSV는 -0.06%입니다. 공식 CSV에는 먼 가격의 매도 콜 2건만 있고 매수 레그가 없어 같은 기준으로 비교할 수 없습니다. 값을 맞추려 조정하지 않았습니다
- **보유종목 기준일**: 공식 CSV 기준일이 2026-11-30으로 수집일(2026-11-28)보다 늦습니다. 파일에 적힌 날짜 그대로 둡니다
- 상장 첫날(2022-08) N-PORT에는 옵션이 없습니다. 상장 폐지·인수된 종목은 월별 구성에서 '섹터 미확인'으로 나올 수 있습니다

## TR 비교 파일이 다른 점

`schd-tracker`·`jepq-tracker`·`jepi-tracker`는 `scripts/tr_compare.py`가 똑같은 5종판(JEPI·JEPQ·QQQ·SCHD·SPY, 시작일 2022-05-04)이고 세 곳을 같이 고치는 규칙입니다. SPYI는 2022-08-30 상장이라 6종으로 늘리면 시작일이 바뀌어 그 규칙을 지킬 수 없습니다. 그래서 `spyi-tracker` 안에서만 쓰는 6종판(SPYI·JEPI·JEPQ·QQQ·SCHD·SPY, 시작일 2022-08-30)을 따로 두었고, 다른 세 저장소의 파일과 `data/tr_compare.json`은 건드리지 않았습니다. 계산 방식(Adj Close 지수, 7일 주기, 기존 날짜 유지)은 같습니다. 나중에 세 저장소와 합치려면 5종 → 6종판으로 같이 바꿔야 합니다.

## 이 PC에서만 필요한 우회

이 PC는 사용자 폴더 경로에 한글이 있어 `yfinance`(curl_cffi)가 인증서 파일을 못 찾습니다. certifi의 `cacert.pem`을 영문 경로(`C:/Users/Public/certtmp/cacert.pem`)로 복사하고 `CURL_CA_BUNDLE`·`SSL_CERT_FILE`·`REQUESTS_CA_BUNDLE` 환경변수를 그 경로로 지정하면 받아집니다. GitHub Actions 서버에서는 필요 없어 코드에는 넣지 않았습니다.

## 손으로 고칠 때

- 값은 `data/*.json`에서 고칩니다. 엑셀은 다음 갱신 때 새로 만들어지므로 엑셀에서 고친 내용은 남지 않습니다.
- 다음 분배 일정을 직접 넣으려면 `data/meta.json`의 `schedule.rows`에 `ex`·`record`·`pay`·`kind`(`income`)를 넣고 `source`·`checked`를 고칩니다.
- 공식 수익률을 손으로 고칠 때는 `official`의 `value`(소수, 11.84% → 0.1184)와 `asOf`를 같이 고칩니다.
- 국내 ETF 총보수가 바뀌면 `data/kr_etf.json`의 `fee`를, 분배 기준일이 월말↔월중으로 바뀌면 `timing`을 고칩니다. 새 ETF를 추가하면 상장일 `listed`(YYYY-MM-DD)도 넣습니다.
- 한글 종목명이 없는 종목은 영문명으로 나옵니다. `data/meta.json`의 `names_ko`에 티커별로 추가합니다.
- Actions 탭 → `SPYI 데이터 자동 갱신` → `Run workflow`로 언제든 수동 실행할 수 있습니다.

## 로컬에서 보기

`index.html`을 더블클릭하면 데이터를 못 읽습니다(브라우저 보안). 폴더에서 `python -m http.server` 실행 후 http://localhost:8000 으로 엽니다.

출처: NEOS Funds, SEC EDGAR(Form N-PORT), OpenFIGI, stockanalysis, wisesheets, Nasdaq.com, Yahoo Finance, 다음금융(하나은행 고시 환율), 위키백과(S&P 500 구성종목), FunETF, 금융투자협회. 특정 종목의 매수·매도를 권하는 자료가 아닙니다.
