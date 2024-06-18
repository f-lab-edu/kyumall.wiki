# 1. 상품(prodcut) 파트 소개
> 상품 파트란, 쇼핑몰의 상품과 연관된 기능을 모아놓은 파트로, `카테고리(category)`, `상품(product)`, `상품댓글(comment)`, `장바구니(cart)`, `재고(stock)`를 모아놓은 파트 입니다.

# 2. 세부 파트 목록
- `카테고리(category)`
- `상품(product)`
- `상품댓글(comment)`
- `장바구니(cart)`
- `재고(stock)`

# 3. 세부파트
## 3-1. 카테고리 (category)
### Client 기능
- 기능 목록
  - [카테고리 조회](https://github.com/f-lab-edu/kyumall/wiki/%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC-%EC%A1%B0%ED%9A%8C)
  - [카테고리에 해당하는 상품 조회](https://github.com/f-lab-edu/kyumall/wiki/%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC%EC%97%90-%ED%95%B4%EB%8B%B9%ED%95%98%EB%8A%94-%EC%83%81%ED%92%88-%EC%A1%B0%ED%9A%8C)

### Admin 기능

## 3-2. 상품 (product)
### client 기능
- 기능 목록
  - 모든 상품 목록 조회 (페이징 적용)
  - id로 상품 조회
### admin 기능
- 기능 목록
  - 상품 생성

## 3-3. 상품 댓글 (comment)
> 상품에 대해 유저들이 댓글을 달 수 있습니다. 댓글에 대한 대댓글도 가능하지만, 1 뎁스만 가능합니다.
### client 기능  
#### 기능 목록
- POST `/products/{id}/comments` : 상품에 댓글 추가
- GET `/products/{id}/comments` : 상품의 댓글 조회 (페이징)
- PUT `/products/{id}/comments/{commentId}` : 댓글 수정
- DELETE `/products/{id}/comments/{commentId}` : 댓글 삭제
- PUT `/products/{id}/comments/{commentId}/update-rating` : 댓글 좋아요/싫어요
- POST `/products/{id}/comments/{commentId}/reply` : 대댓글 추가
- GET `/products/{id}/comments/{commentId}/reply` : 대댓글 목록 조회 (페이징)
### 3-2-2. admin 기능
- 기능 목록
  - 상품 생성
  - id에 해당하는 상품의 재고 변경