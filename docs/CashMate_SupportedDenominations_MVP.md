# Cash Mate 초기 지원 권종 정리

## 1. 문서 목적

- 이 문서는 Cash Mate MVP에서 실제로 지원할 초기 권종 범위를 정의한다.
- 기준은 `초기 여행자 사용성`, `현재 통용성`, `구현 안정성`이다.
- 법정통화 전체가 아니라, 초기 MVP에서 우선 지원할 권종 중심으로 정리한다.

## 2. 권종 분류 원칙

- `기본 지원`: 계산, 지갑 입력, 일러스트 제작, 메타데이터 제공 모두 지원
- `보조 지원`: 법적으로 통용되거나 드물게 마주칠 수 있으나, 초기 UI에서는 숨기거나 예외 처리
- `초기 제외`: 초기 MVP에서는 메타데이터/일러스트/계산 대상에서 제외

## 3. 통화별 초기 지원 권종

### 3.1 KRW - 대한민국 원

#### 기본 지원

- 지폐: 50,000원, 10,000원, 5,000원, 1,000원
- 동전: 500원, 100원, 50원, 10원

#### 보조 지원

- 동전: 5원, 1원

#### 메모

- 5원과 1원은 현재 통용 화폐이지만 여행자 현금 결제에서 마주칠 빈도가 매우 낮다.
- 초기 MVP에서는 기본 화면 노출에서 제외하고, 필요 시 추후 활성화 가능한 구조로 설계한다.

### 3.2 JPY - 일본 엔

#### 기본 지원

- 지폐: 10,000엔, 5,000엔, 2,000엔, 1,000엔
- 동전: 500엔, 100엔, 50엔, 10엔, 5엔, 1엔

#### 보조 지원

- 없음

#### 메모

- 2,000엔권은 흔하지 않지만 현재 발행 권종이므로 기본 지원에 포함한다.

### 3.3 EUR - 유로

#### 기본 지원

- 지폐: 5유로, 10유로, 20유로, 50유로, 100유로, 200유로
- 동전: 2유로, 1유로, 50센트, 20센트, 10센트, 5센트, 2센트, 1센트

#### 보조 지원

- 지폐: 500유로

#### 메모

- 500유로권은 더 이상 생산되지 않지만 법정통화이며 유통 중일 수 있다.
- 초기 MVP에서는 기본 노출에서 제외하고, 후속 지원 여부를 별도 결정한다.

### 3.4 USD - 미국 달러

#### 기본 지원

- 지폐: 100달러, 50달러, 20달러, 10달러, 5달러, 1달러
- 동전: 25센트, 10센트, 5센트, 1센트

#### 보조 지원

- 지폐: 2달러
- 동전: 1달러 코인, 50센트 코인

#### 메모

- 2달러 지폐와 1달러/50센트 동전은 현재 통용될 수 있으나 일상 여행 결제에서 빈도가 낮다.
- 초기 MVP에서는 기본 화면 노출에서 제외한다.

### 3.5 CNY - 중국 위안

#### 기본 지원

- 지폐: 100위안, 50위안, 20위안, 10위안, 5위안, 1위안
- 동전: 1위안, 5자오, 1자오

#### 보조 지원

- 없음

#### 메모

- 초기 MVP는 현재 유통되는 5차 인민폐 기준으로 구성한다.
- 5자오, 1자오는 동전 기준으로 지원한다.

### 3.6 THB - 태국 바트

#### 기본 지원

- 지폐: 1,000바트, 500바트, 100바트, 50바트, 20바트
- 동전: 10바트, 5바트, 2바트, 1바트, 50사땅, 25사땅

#### 보조 지원

- 없음

#### 메모

- 25사땅과 50사땅은 사용 빈도가 낮지만 현재 통용되므로 기본 지원에 포함한다.

## 4. 구현 우선순위 제안

### 4.1 1차 구현

- KRW
- JPY
- USD
- EUR

### 4.2 2차 구현

- CNY
- THB

### 4.3 이유

- 1차 구현 통화는 여행 빈도와 자료 접근성이 상대적으로 좋다.
- 2차 구현 통화는 권종 자체는 단순하지만 자료 수집 및 검수 시간이 더 필요할 수 있다.

## 5. 공통 메타데이터 필드 권장안

- `currency_code`
- `country_code`
- `value_minor`
- `display_name_ko`
- `display_name_local`
- `aliases`
- `kind`
- `front_asset_path`
- `back_asset_path`
- `is_active`
- `is_default_visible`
- `sort_order`
- `accessibility_label`

## 6. UI 노출 정책

- `기본 지원` 권종은 지갑 입력, 계산, 화폐 가이드, 검토 화면에 모두 노출한다.
- `보조 지원` 권종은 데이터 구조에는 포함 가능하게 설계하되, 초기 UI에서는 숨기거나 고급 옵션으로 분리한다.
- `초기 제외` 권종은 MVP에서 완전히 제외한다.

## 7. 개발 메모

- 금액 계산은 모든 통화에 대해 공통 엔진을 사용한다.
- 차이는 권종 목록, 소수점 자리수, 표시 포맷, 기본 노출 권종에서만 발생하게 설계한다.
- 통화별 예외가 생기더라도 계산 엔진 분기보다 메타데이터 정책으로 해결하는 쪽을 우선한다.

## 8. 참고 출처

- KRW: 한국은행 현용은행권 / 현용주화
- JPY: Bank of Japan `Banknotes and Coins in Use`
- EUR: ECB `Current banknotes`, ECB `Coins`, European Commission `Types of euro coins`
- USD: U.S. Currency Education Program `The Seven Denominations`, U.S. Mint `Circulating Coins`
- CNY: 중국인민은행 제5세트 인민폐 관련 안내, 중국정부망 2019/2020년권 발행 공고
- THB: Bank of Thailand `Current Banknotes in Circulation`, 통용 화폐 기준의 현행 바트 권종 구성

## 9. 공식 문서 사이트 링크

### 9.1 KRW - 대한민국 원

- 한국은행 현용은행권: https://www.bok.or.kr/portal/main/contents.do?menuNo=200017
- 한국은행 현용주화: https://www.bok.or.kr/portal/main/contents.do?menuNo=200367

### 9.2 JPY - 일본 엔

- Bank of Japan `Banknotes and Coins in Use`: https://www.boj.or.jp/en/note_tfjgs/note/valid/
- Bank of Japan `Outline of Banknotes and Coins`: https://www.boj.or.jp/en/note_tfjgs/note/outline/index.htm

### 9.3 EUR - 유로

- ECB `Current banknotes`: https://www.ecb.europa.eu/euro/banknotes/current/html/index.en.html
- ECB `Denominations`: https://www.ecb.europa.eu/euro/banknotes/current/denominations/html/index.en.html
- ECB `Coins`: https://www.ecb.europa.eu/euro/coins/html/index.en.html
- European Commission `Types of euro coins`: https://economy-finance.ec.europa.eu/euro/euro-coins-and-notes/euro-coins_en

### 9.4 USD - 미국 달러

- U.S. Currency Education Program `The Seven Denominations`: https://www.uscurrency.gov/denominations
- U.S. Mint `Circulating Coins`: https://www.usmint.gov/learn/coins-and-medals/circulating-coins

### 9.5 CNY - 중국 위안

- 中国人民银行 `第五套人民币简介`: https://lanzhou.pbc.gov.cn/lanzhou/117124/2417438/index.html
- 中国政府网 `人民银行将发行2019年版第五套人民币`: https://www.gov.cn/xinwen/2019-04/29/content_5387412.htm
- 中国政府网 계열 `2020年版第五套人民币5元纸币` 안내: https://www.jcgov.gov.cn/dtxx/zxts/202011/t20201103_1261022.shtml

### 9.6 THB - 태국 바트

- Bank of Thailand `Current Banknotes in Circulation`: https://www.bot.or.th/en/our-roles/banknotes/History-and-Series-of-Banknote-And-Commemorative/current-series-of-banknotes.html
- Bank of Thailand `Banknotes`: https://www.bot.or.th/en/our-roles/banknotes.html
- Bank of Thailand `Banknote Reproduction Guidelines`: https://www.bot.or.th/en/our-roles/banknotes/on-ads.html
