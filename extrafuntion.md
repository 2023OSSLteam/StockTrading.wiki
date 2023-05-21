## B : 주식 매수
주식 구매 기능
이름, 계좌번호, 비밀번호로 User 계좌로 접근 후,
KOSPI200 데이터 내에 있는 주식이라면,  매수하고자 하는 종목의 입력과 주식 수를 입력 후,
매수 진행 
```C++
void buy(vector<account> &users, map<string, vector<int>> stockdata)
```
### Parameters
- vector\<account\> &users : User 데이터들이 account structure vector 형태로 저장
- map\<string, vector\<int\>\>& stocks : KOSPI 200 Data로, key값이 종목명 value값이 시계열 데이터


<img src="https://github.com/2023OSSLteam/StockTrading/blob/main/screenshots/%EC%A3%BC%EC%8B%9D%EB%A7%A4%EC%88%98(B).png" width="500" height="800">

<!-- ---------------------------------------- -->

## S : 주식 매도  
보유 중인 주식 판매

```C++
void sell(vector<account> &users, map<string, vector<int>> stockdata)
```

### Parameters
- vector\<account\> &users : User 데이터들이 account structure vector 형태로 저장
- map\<string, vector\<int\>\>& stocks : KOSPI 200 Data로, key값이 종목명 value값이 시계열 데이터

<img src="https://github.com/2023OSSLteam/StockTrading/blob/main/screenshots/%EC%A3%BC%EC%8B%9D%20%EB%A7%A4%EB%8F%84(S).png" width="500" height="800">


<!-- ---------------------------------------- -->

## G : 차트 생성  
회원이 원하는 기업의 한 달 또는 세 달간의 차트 생성
```C++
void graph(map<string, vector<int>> stockdata)
```
### Parameters
- map\<string, vector<int\>\>& stocks : KOSPI 200 Data로, key값이 종목명 value값이 시계열 데이터.

<img src="https://github.com/2023OSSLteam/StockTrading/blob/main/screenshots/%EC%B0%A8%ED%8A%B8%20%EA%B7%B8%EB%A6%AC%EA%B8%B0(G)-1.png" width="500" height="800">

<img src="https://github.com/2023OSSLteam/StockTrading/blob/main/screenshots/%EC%B0%A8%ED%8A%B8%20%EA%B7%B8%EB%A6%AC%EA%B8%B0(G)-2.png" width="500" height="800">


<!-- ---------------------------------------- -->

## O : 우수 고객  
총 평가 금액이 가장 높은 순의 회원 출력
```C++
void ranking(vector<account> users)
```
### Parameters
- vector\<account\> users : User 데이터들이 account structure vector 형태로 저장


<img src="https://github.com/2023OSSLteam/StockTrading/blob/main/screenshots/%EC%9A%B0%EC%88%98%20%EA%B3%A0%EA%B0%9D%20%EB%AA%A9%EB%A1%9D(O).png" width="400" height="800">


<!-- ---------------------------------------- -->

## W : 일괄 청산  
User가 보유한 모든 주식을 매도 후 계좌 정보를 업데이트 합니다.  
```C++
void sellALL(vector<account>& users)
```
### Parameters
- vector\<account\> &users : User 데이터들이 account structure vector 형태로 저장


<img src="https://github.com/2023OSSLteam/StockTrading/blob/main/screenshots/%EC%A3%BC%EC%8B%9D%20%EC%A0%84%EB%9F%89%20%EB%A7%A4%EB%8F%84(W)-1.png" width="400" height="600">
<img src="https://github.com/2023OSSLteam/StockTrading/blob/main/screenshots/%EC%A3%BC%EC%8B%9D%20%EC%A0%84%EB%9F%89%20%EB%A7%A4%EB%8F%84(W)-2.png" width="400" height="200">

<!-- ---------------------------------------- -->

## N : 주식 데이터 업데이트
KOSPI 200의 모든 주식 가격이 -10% ~ 10% 변합니다.  
```C++
void goNextDay(map<string, vector<int>>& stocks, vector<account>& users)
```
### Parameters
- map\<string, vector\<int\>\>& stocks : KOSPI 200 Data로, key값이 종목명 value값인 시계열 데이터

<img src="https://github.com/2023OSSLteam/StockTrading/blob/main/screenshots/goNextDay_1.png?raw=true" width="500" height="350">  
<img src="https://github.com/2023OSSLteam/StockTrading/blob/main/screenshots/goNextDay_2.png?raw=true" width="500" height="200">  
<img src="https://github.com/2023OSSLteam/StockTrading/blob/main/screenshots/goNextDay_3.png?raw=true" width="500" height="350">  

<!-- ---------------------------------------- -->

## I : RSI 보조 지표
검색한 주식의 최근 5일간의 RSI 값을 계산합니다.

```C++
void calculateRSI(map<string, vector<int>>& stocks, string stockName)
```
### Parameters
- map\<string, vector\<int\>\>& stocks : KOSPI 200 Data로, key값이 종목명 value값이 시계열 데이터
- string stockName : RSI 산출할 종목 이름

**RSI**는 과매수 / 과매도를 판단할 수 있는 하나의 지표입니다.
계산 방식은 아래와 같습니다.

$$RSI = 100 - (100 / (1 + RS))$$

$$RS = 14일간 평균 상승액 / 14일간 동안의 평균 하락액$$

RS 계산 방법:
1. 각 기간의 종가 간의 차이를 계산합니다.
2. 상승액(양수 차이)과 하락액(음수 차이)을 분리합니다.
3. 14일 동안의 평균 상승액(AG)을 상승액들의 합을 14으로 나누어 계산합니다.
4. 14일 동안의 평균 하락액(AL)을 하락액들의 합을 14으로 나누어 계산합니다.
5. RS를 AG를 AL로 나누어 계산합니다.


<img src="https://github.com/2023OSSLteam/StockTrading/blob/main/screenshots/%EC%A3%BC%EC%8B%9D%20RSI%20%EA%B3%84%EC%82%B0(I).png" width="400" height="200">

<!-- ---------------------------------------- -->


## P : 포트폴리오 비중 출력
User가 보유 중인 주식들과 현금의 총 비중을 출력합니다.
```C++
void viewPortfolio(account u)
```
### Parameters
- account u : User의 계좌 정보


<img src="https://github.com/2023OSSLteam/StockTrading/blob/main/screenshots/%ED%8F%AC%ED%8A%B8%ED%8F%B4%EB%A6%AC%EC%98%A4%20%ED%99%95%EC%9D%B8(P).png" width="400" height="350">

<!-- ---------------------------------------- -->

## F : 고점 대비 과대 낙폭 주식 검색
KOSPI200 내의 N% 이상 하락한 모든 주식을 출력합니다.

```C++
void fallSearch(map<string, vector<int>>& stocks, int fallRate)
```
### Parameters
- map\<string, vector\<int\>\>& stocks : KOSPI 200 Data로, key값이 종목명 value값이 시계열 데이터
- int fallRate : 고점 대비 하락한 비율 값


<img src="https://github.com/2023OSSLteam/StockTrading/blob/main/screenshots/%EB%A7%8E%EC%9D%B4%20%EB%96%A8%EC%96%B4%EC%A7%84%20%EC%A3%BC%EC%8B%9D%20%EA%B2%80%EC%83%89(F).png" width="450" height="700">

<!-- ---------------------------------------- -->

## E : User 수익률 순위 기준 출력
수익률이 높은 순서대로 User의 이름 / 계좌번호 / 수익률을 출력합니다.
```C++
void whoBest(vector<account>& users)
```
### Parameters
- vector\<account\> &users : User 데이터들이 account structure vector 형태로 저장


<img src="https://github.com/2023OSSLteam/StockTrading/blob/main/screenshots/%EC%88%98%EC%9D%B5%EB%A5%A0%20%EC%9A%B0%EC%88%98%20%EB%AA%A9%EB%A1%9D(E).png" width="400" height="300">

<!-- ---------------------------------------- -->


## V : 현재 주식 시세 출력
지정한 개수만큼의 KOSPI200내의 주식의 이름, 현재 가격, 변화율을 출력합니다.
```C++
void printNowStock(map<string, vector<int>>& stocks, int rank)
```

### Parameters
- map\<string, vector\<int\>\>& stocks : KOSPI 200 Data로, key값이 종목명 value값이 시계열 데이터
- int rank : 출력할 주식의 수

<img src="https://github.com/2023OSSLteam/StockTrading/blob/main/screenshots/goNextDay_1.png?raw=true" width="500" height="350">