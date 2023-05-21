# Stock Trading System  
Stock Trading System은 국내 주식 거래를 위한 C++ 기반 시스템으로 사용자의 계좌 포트폴리오를 효과적으로 관리하고  
[코스피200](https://namu.wiki/w/KOSPI200) 주식 시장에 대한 데이터 및 보조 지표를 제공합니다.

## Content  
- [CRUD PART](https://github.com/2023OSSLteam/StockTrading/wiki/CRUD)  
- [DataBase PART](https://github.com/2023OSSLteam/StockTrading/wiki/DataBase)  
- [Etxra Function PART](https://github.com/2023OSSLteam/StockTrading/wiki/extrafuntion)  

## DataBase 출처  
한국거래소 KRX에서 제공하는 데이터를 Python Pykrx API를 사용하여 수집한 후  
Pandas로 재구성하였습니다.  

- [한국거래소 KRX](http://www.krx.co.kr/main/main.jsp)  
- [Pykrx](https://github.com/sharebook-kr/pykrx)  
- [Data Scrapping Code](https://github.com/2023OSSLteam/StockTrading/blob/main/ossproject/data/stock.py)  

## Schedule
| Date       | Event                   |
|------------|-------------------------|
| **Week 10** | **IDEA 구상** 및 **협업 Github repo 생성** |
| **Week 11** | **StockDB, UserDB 구현** 및 **CRUD 구현** |
| **Week 12** | **Extra Function** **구현 및 CRUD Bug Fix** |
| **Week 13** | **최종 점검** 및 **Google Form 제출**|


## Co-Developer

| 김성은 | 김성지 |
|---------|------------|
| ![User 2](https://avatars.githubusercontent.com/u/98140860?v=4)       | ![User 1](https://avatars.githubusercontent.com/u/130415523?v=4) |
| 포항에서 **AI Quant Developer**를 꿈꾸다..!! | "" |

### Position of 김성은

- KOSPI200 Data Scraping <br> 
- DataBase 구축  <br> 
- LoadData 기능 구현 <br> 
- sellALL 기능 구현  <br> 
- goNextDay 기능 구현  <br> 
- fallSearch 기능 구현  <br> 
- viewPortfolio 기능 구현  <br> 
- calculateRSI 기능 구현  <br> 
- 수익률 순위 출력 기능 구현 <br> 

### Position of 김성지
- CRUD 구축  <br>
- 구매 및 판매 기능 구축<br>
- 차트 기능 구축<br>
- 우선 순위 기능 구축<br>

- 현재 주식 시세 출력