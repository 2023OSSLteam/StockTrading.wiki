## **Stock Strucuture**  
  
   
| Data         | Variable          | Type   | Description                                    |
|--------------|------------------|--------|------------------------------------------------|
| 종목명       | name             | string | 해당 주식의 이름                                |
| 매입가격     | purchase_price   | double | 해당 주식 매수 당시의 주식 가격                 |
| 현재가       | current_price    | double | 현재 해당 주식의 가격                           |
| 보유 수량   | purchase_amount  | int    | 해당 주식 보유량                               |
| 총 매입금액 | evaluation_amount | double | 해당 주식을 매입한 가격으로 매입가격과 보유 수량의 곱 |
| 총 평가금액 | holding_amount   | double | 해당 주식의 현재 가치 가격으로 현재가격과 보유 수량의 곱 |
  
- [Stock Strucuture Sample](https://github.com/2023OSSLteam/StockTrading/blob/main/ossproject/data/userdata/1234-5678.txt)

## **Account Strucuture**  

  
| Data       | Variable         | Type   | Description |
|------------|------------------|--------|-------------|
| 소유주 이름      | owner_name | string | 계좌 소유자의 이름 *e.g. 홍길동* |
| 계좌번호    | accountID | string |시스템 상에 등록된 사용자의 계좌번호 *e.g. 1234-5678* |
| 계좌 비밀번호 | password | string |시스템 상에 등록된 사용자의 계좌 비밀번호 *e.g. 1234*|
| 보유 주식 데이터 | stockOwned | map    | 소유주의 보유 종목명, 종목 주가, 각 종목 수익률, 각 종목 매입 단가, 각 평가 금액을 담은 데이터 set|
| 매입 금액 | purchaseAmount | int    | 총 주식 매입 금액 = 보유 주식 데이터의 각 종목 평균 단가의 합 |
| 평가 금액 | totalStockValue  | int    | 총 주식 평가 금액 = 보유 주식 데이터의 각 종목 평가 금액의 합 |
| 총 자산 | asset  | int    | 평가 금액과 예수금을 합한 값 |
| 예수금 | cash | int    | 현재 잔여 현금 |
| 계좌 수익률 | assetReturnRatio | float  | 매입 금액과 평가 금액의 가격 비율 *e.g. 14%*|
| 계좌 수익 | assetReturnValue | int    | 평가 금액 - 매입 금액 *e.g. 124,000*|

- [Account Strucuture Sample](https://github.com/2023OSSLteam/StockTrading/blob/main/ossproject/data/userdata/user.txt)

## **Stock Time Series Data Strucuture**  

| Data                | Variable          | Type            | Description                                       |
|---------------------|-------------------|-----------------|---------------------------------------------------|
| 종목 명              | stocks.first      | string           | KOSPI200 상장된 주식 이름 목록                      |
| 6개월 종가 데이터   | stocks.second    | vector\<int>     | KOSPI200 상장된 주식의 최근 6개월 종가 데이터 |

- [Stock Time Series Data Strucuture Sample](https://github.com/2023OSSLteam/StockTrading/blob/main/ossproject/data/stockdata.txt)