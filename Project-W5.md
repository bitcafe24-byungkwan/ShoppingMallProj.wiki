# 작업계획

| API                | url                             | 예상일정     | 예상소요시간 | 개발완료 | 비고 |
| ------------------ | ------------------------------- | ------------ | ------------ | -------- | ---- |
| ~~회원가입~~       | ~~POST:/users~~                 | ~~7.17(3W)~~ | ~~1h~~       | ~~7.22~~ | 완료 |
| ~~중복체크~~       | ~~GET:/users/idcheck~~          | ~~7.18(3W)~~ | ~~0.25h~~    | ~~7.22~~ | 완료 |
| **로그인**         |                                 | 8.2(5W)      | 2h           |          |      |
| **로그아웃**       |                                 | 8.2(5W)      | 2h           |          |      |
| ~~회원정보리스트~~ | ~~GET:/users/list/{int:page}~~  | ~~7.18(3W)~~ | ~~0.5h~~     | ~~7.22~~ | 완료 |
| ~~회원정보수정~~   | ~~PUT:/users~~                  | ~~7.18(3W)~~ | ~~0.5h~~     | ~~7.23~~ | 완료 |
| ~~회원정보삭제~~   | ~~DEL:/users/{long:idNum}~~     | ~~7.18(3W)~~ | ~~0.25h~~    | ~~7.23~~ | 완료 |
| **회원정보검색**   |                                 | 8.2(5W)      | 2.5h         |          |      |
| **주문 상세조회**  | GET:/order/{long:orderNum}      | 7.31(5W)     | 1.5h         | 8.1      |      |
| **주문 상태조회**  | GET:/order/{long:orderNum}      | 8.1(5W)      | 1h           | 8.1      |      |
| **배송 상태조회**  | GET:/order/{long:orderNum}      | 8.1(5W)      | 1h           | 8.1      |      |
| ~~상품 추가~~      | ~~POST:/product~~               | ~~7.24(4W)~~ | ~~3h~~       | ~~7.26~~ | 완료 |
| ~~상품 삭제~~      | ~~DEL:/product/{long:prodNum}~~ | ~~7.24(4W)~~ | ~~2h~~       | ~~7.28~~ | 완료 |
| ~~상품 수정~~      | ~~PUT:/product/{long:prodNum}~~ | ~~7.24(4W)~~ | ~~2h~~       | ~~7.28~~ | 완료 |
| **상품 검색**      |                                 | 8.2(5W)      | 2.5h         |          |      |
| ~~상품 조회~~      | ~~GET:product/list/{int:page}~~ | ~~7.25(4W)~~ | 2h           | 7.27     | 완료 |
| ~~상품 상세정보~~  | ~~GET:product/{long:prodNum}~~  | ~~7.26(4W)~~ | 1h           | 7.28     | 완료 |
| **장바구니 추가**  | POST:/bucket                    | 7.30(5W)     | 2h           | 8.4      |      |
| **장바구니 삭제**  | DEL:/bucket/{long:bucketNum}     | 7.30(5W)     | 1h           | 8.4      |      |
| **장바구니 조회**  | GET:/bucket                     | 7.31(5W)     | 1.5h         | 8.4      |      |
| **상품 주문**      | POST:/order                     | 7.30(5W)     | 2h           | 8.1      |      |
| **상품 결제**      |                                 | 8.1(5W)      | 2h           |          |      |
| **주문취소**       | DEL:/order/{long:orderNum}      |              |              | 8.1      | 추가 |
| **주문조회**       | GET:/order/list/{int:page}      |              |              | 8.1      | 추가 |
| **장바구니 변경**  | PUT:/bucket                     |              |              | 8.4      | 추가 |

# 작업 결과



#### 주문상세조회, 주문상태조회, 배송상태조회 

- REQUEST
  - GET:/order/{long:orderNum}
  - params: orderNum, userNum(session)
- RESPONSE
  - 200
    - 성공
  - 403
    - 인증오류(todo)
  - 500
    - 서버 내부 오류
- 지연사유
  - order관련 작업을 각 API순이 아닌 dao -> service -> controller 순으로 작업
- 대책
  - 8.1일 일괄 완료

#### 상품주문

- REQUEST
  - POST:/order
  - params: OrderVo
- RESPONSE
  - 200 :
    - 성공
  - 500
    - 서버 내부 오류
- 지연사유
  - order관련 작업을 각 API순이 아닌 dao -> service -> controller 순으로 작업
- 대책
  - 8.1일 일괄 완료

#### 주문취소

- REQUEST
  - DEL:/order/{int:productNum}
  - params: 취소 주문 번호, userNum(session)
- RESPONSE
  - 200 :
    - 취소 성공
  - 500
    - 서버 내부 오류
- 추가사유
  - 제가 곰곰히 생각해보니 주문 취소는 너무도 당연히 있어야할 내용인데 계획에 안넣어놨었습니다.

#### 주문조회

- REQUEST
  - GET:/order/list/{int:page}
  - params: 조회 ID 번호
- RESPONSE
  - 200 :
    - 성공 최대 15개 : {{usr0+15x},{usr1+15x},...,{usr14+15x}}
  - 500
    - 서버 내부 오류
- 추가사유
  - 제가 곰곰히 생각해보니 주문 리스트 조회는 너무도 당연히 있어야할 내용인데 계획에 안넣어놨었습니다.

#### 장바구니 추가

- REQUEST
  - POST:/bucket
  - params: 추가 상품 정보
- RESPONSE
  - 200 :
    - 성공
  - 500
    - 서버 내부 오류

#### 장바구니 삭제

- REQUEST
  - DEL:/bucket/{long:bucketNum}
  - params: 취소 장바구니 번호
- RESPONSE
  - 200 :
    - 성공
  - 500
    - 서버 내부 오류

#### 장바구니 조회

- REQUEST
  - GET:/bucket
  - params: session 정보
- RESPONSE
  - 200 :
    - 성공 (+ 장바구니 상품들)
  - 500
    - 서버 내부 오류

#### 장바구니 변경

- REQUEST
  - PUT:/bucket
  - params: BucketVo (변경 수량, 변경 상품)
- RESPONSE
  - 200 :
    - 성공
  - 500
    - 서버 내부 오류
- 추가사유
  - 장바구니는 수량 변경등이 가능해야하는데 그걸 제가 잊고 있었습니다.



# Test code

[src/test/..](https://github.com/bitcafe24-byungkwan/ShoppingMallProj/tree/dev/src/test/)



# TODO

1. 로그인/로그아웃 및 보안 관련 일체 : backend에서 어떤식으로 구현해야하는지에 대한 감이 없어서 진행못함  auth 서버를 직접 구현해본 후 적용 예정
2. DB 스키마 변경 : 기존의 취소, 삭제 등의 기능은 모두 레코드들을 삭제하는 방식으로 구현되어 있으나, 유효성에 대한 칼럼을 추가하여 그 부분을 변경하는 식으로 변경하고 싶음. DB에서 그냥 지워버리면 단점이 더 많다고 판단됨 (과거 구매내역에서 삭제 상품 조회 불가 등)
3. 검색 : 간단할 줄 알았으나 생각보다 복잡하여 패배. 시간은 지연되었으나 해낼 것입니다.
4. 결제 : 본 프로젝트에서는 무조건 성공이라 상관 없지만, 실제로 결제 실패는 빈번하게 일어나는 일인 만큼 이에 대한 처리 방법을 고민해봐야 함
5. 옵션 : 트리 구조를 인접리스트 형태로 저장하는데 수정에 취약하여 옵션 전체를 삭제 후 다시 인서트 하는 방식을 사용중인데 맘에 들지 않는다.
6. FE
7. DB 사망 : TEST용 database가 자꾸 알수없는 이유로 정지된다. 가볍게 찾아보니 configure에 문제가 있어 보이는데 현재까지는 재가동이 빠르므로 그냥 사용했으나, 시간 여유가 된다면 고쳐볼 것임