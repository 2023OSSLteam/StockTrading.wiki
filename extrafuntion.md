## B : 주식 매수
주식 구매 기능
이름, 계좌번호, 비밀번호로 User 계좌로 접근 후,
KOSPI200 데이터 내에 있는 주식이라면, 매수하고자 하는 종목의 입력과 주식 수를 입력 후,
매수 진행 
```C++
void buy(vector<account> &users, map<string, vector<int>> stockdata)
```
## S : 주식 매도  
```C++
void sell(vector<account> &users, map<string, vector<int>> stockdata)
```
현 보유 중인 주식 판매

## G : 차트 생성  
회원이 원하는 기업의 한 달 또는 세 달간의 차트 생성
```C++
void graph(map<string, vector<int>> stockdata)
```
- map<string, vector<int>>& stocks : KOSPI 200 Data로 key값이 종목명 value값이 시계열 데이터

## O : 우수 고객  
총 평가 금액이 가장 높은 순의 회원 출력
```C++
void ranking(vector<account> users)
```

## W : 일괄 청산  
```C++
void sellALL(vector<account>& users)
```
## N : 주식 데이터 업데이트
```C++
void goNextDay(map<string, vector<int>>& stocks, vector<account>& users)
```
- map<string, vector<int>>& stocks : KOSPI 200 Data로 key값이 종목명 value값이 시계열 데이터

## I : RSI 보조 지표
```C++
void calculateRSI(map<string, vector<int>>& stocks, string stockName)
```
- map<string, vector<int>>& stocks : KOSPI 200 Data로 key값이 종목명 value값이 시계열 데이터

## P : 포트폴리오 비중 출력
```C++
void viewPortfolio(account u)
```
## F : 고점 대비 과대 낙폭 주식 검색
```C++
void fallSearch(map<string, vector<int>>& stocks, int fallRate)
```
- map<string, vector<int>>& stocks : KOSPI 200 Data로 key값이 종목명 value값이 시계열 데이터

## E : User 수익률 순위 기준 출력
```C++
void whoBest(vector<account>& users)
```


## V : 현재 주식 시세 출력
```C++
void printNowStock(map<string, vector<int>>& stocks, int rank)
```

### Parameters
- map<string, vector<int>>& stocks : KOSPI 200 Data로 key값이 종목명 value값이 시계열 데이터
- int rank : 출력할 주식의 수