## B : 구매 기능
주식 구매 기능

데이터 내에 있는 주식이라면 구매 가능

이름, 계좌번호, 비밀번호 필요

## S : 판매 기능
```C++
void sell(vector<account> &users, map<string, vector<int>> stockdata)
```
현 보유 중인 주식 판매

## G : 차트 생성
회원이 원하는 기업의 한 달 또는 세 달간의 차트 생성
```C++
void graph(map<string, vector<int>> stockdata)
```

## O : 우수 고객
총 평가 금액이 가장 높은 순의 회원 출력
```C++
void ranking(vector<account> users)
```

## 일괄 청산
```C++
void sellALL(vector<account>& users)
```
## 주식 데이터 업데이트
```C++
void goNextDay(map<string, vector<int>>& stocks, vector<account>& users)
```
## RSI 보조 지표
```C++
void calculateRSI(map<string, vector<int>>& stocks, string stockName)
```
## 포트폴리오 비중 출력
```C++
void viewPortfolio(account u)
```
## 고점 대비 과대 낙폭 주식 검색
```C++
void fallSearch(map<string, vector<int>>& stocks, int fallRate)
```
## User 수익률 순위 기준 출력
```C++
void whoBest(vector<account>& users)
```