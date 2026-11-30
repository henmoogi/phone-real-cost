# 휴대폰 실구매가 비교 - 성지 vs 자급제 계산기

휴대폰 판매점('성지') 시세표의 조건을 넣으면, **같은 기간(기본 24개월) 동안 실제로 내는 돈**을 자급제폰과 나란히 계산하는 웹 도구입니다.
단말기값이 싸 보여도 고가 요금제를 몇 달 써야 하고, 부가서비스를 유지해야 하고, 통신사 지원금을 받으면 선택약정 25% 요금할인을 못 받습니다. 이것까지 모두 넣어 비교합니다.

> 📝 소개 글: [네이버 블로그](https://blog.naver.com/henmoogi/224497953526) · 문의·후기는 블로그 댓글로

## 👉 바로 쓰기

**https://henmoogi.github.io/phone-real-cost/**

설치도 가입도 없이 주소만 열면 됩니다. 처음 숫자는 계산 방식을 보여 주는 가상의 예시입니다.

## 비교하는 세 가지

| | 단말기 | 통신 요금 |
|---|---|---|
| ① 성지 | 시세표 가격(내는 돈) 또는 차비(받는 돈), 추가금, 할부면 이자 | 조건 요금제 N개월 → 두 번째 조건(하한) 요금제 N개월 → 평소 요금제. 의무 부가서비스, 잃는 결합 할인, 위약금 |
| ② 자급제 + 같은 통신사 선택약정 | 자급제폰 결제가 | 평소 요금제에서 25% 할인 |
| ③ 자급제 + 알뜰폰 | 자급제폰 결제가 | 알뜰폰 요금 |

## 기능

- 시세표 칸을 그대로 넣기: "차비20/차비10", "12/32"처럼 넣고 번호이동(앞)·기기변경(뒤)을 고르면 단말 가격이 채워집니다(단위 만 원).
- 세 경우의 총비용과 월평균, 성지와의 차이
- **성지와 같아지는 자급제폰 가격**: 자급제폰을 이보다 싸게 사면 자급제가 적게 냅니다.
- 항목별 내역(단말, 할부 이자, 통신 요금, 부가서비스, 결합 할인, 기타)
- 월별 비교 표: 달마다 내는 돈과 누적액, 그달까지 가장 적게 낸 쪽 표시
- 할부 이자는 원리금균등(통신사 할부 기본 연 5.9%, 바꿀 수 있음)

## 계산 가정

- 세 경우 모두 같은 폰이 남으므로 중고 가치는 넣지 않았습니다.
- 선택약정 요금할인은 통신사 지원금을 받지 않은 사람에게 주는 혜택입니다(전기통신사업법 제32조의11). 그래서 공시지원금 조건에는 요금 할인이 없습니다.
- 개통 달의 일할 계산, 데이터 초과 요금, 멤버십은 넣지 않았습니다. 요금은 부가세 포함 표시 요금입니다.
- 지원금과 지급 조건, 요금제·부가서비스의 의무 기간과 위약금은 계약서에 적어야 합니다(전기통신사업법 제32조의15, 같은 법 시행령 제37조의15). 계약서로 확인하세요.

## 서버로 보내는 것이 없습니다

- 페이지는 HTML 파일 하나(`index.html`)입니다. 계산은 브라우저 안에서만 하고, 넣은 값은 그 기기 브라우저에만 저장됩니다.
- 외부에서 불러오는 것은 글꼴(Google Fonts)뿐입니다.

## 한계

- 개인이 만든 비공식 계산 도구이며 결과는 참고용입니다. 실제 조건은 계약서와 판매점 안내로 확인하세요.
- 구매를 권하거나 특정 판매점을 소개하지 않습니다.

---

## English

**Phone Real Cost** is a Korean-language calculator that compares the total cost over 24 months of buying a phone at a discount reseller ("seongji") under its conditions (expensive plan for some months, mandatory add-ons, cash-back) with buying an unlocked phone plus a 25% plan discount or a budget MVNO plan. It also shows the unlocked-phone price at which both options cost the same.
**https://henmoogi.github.io/phone-real-cost/** - everything runs in the browser; nothing is sent to a server.

## 라이선스 License

[MIT](LICENSE). 무보증입니다. No warranty.
