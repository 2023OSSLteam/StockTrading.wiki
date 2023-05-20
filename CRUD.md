## Create : 회원가입 기능

이름, 계좌번호, 비밀 번호 및 자신의 주식 정보 기입 후, 정보 저장 
```C++
void create (vector<account> &users,map<string, vector<int>> stockdata)
```

<img src="https://github.com/2023OSSLteam/StockTrading/blob/main/screenshots/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85(C).png" width="500" height="300"/>


## Read : 회원 검색 및 회원의 정보 출력
User의 이름, 계좌번호, 비밀번호 입력 시 
매입자산, 평가자산, 수익률, 수익, 보유 기업, 매수 평단가, 현재 금액, 보유 수량 출력
```C++
int readall(vector<account> users)
```

## ReadALL : 모든 회원의 개인 정보 출력
관리자 권한을 가진 계좌의 정보(계좌번호, 비밀번호)를 입력하여 ReadALL 접근 시  
모든 User의 매입자산, 평가자산, 수익률, 수익, 보유 기업, 매수 평단가, 현재 금액, 보유 수량 출력
```C++
int readall(vector<account> users)
```

## Update : 고객 정보 업데이트
예수금 충전 및 계좌 변경
```C++
void update(vector<account> users);
```

## Delete : 탈퇴 기능

탈퇴 시 회원의 정보가 데이터에서 완전히 삭제
```C++
void del(vector<account> &users);
```