<html>
<body>

Method | URI | 설명
-- | -- | --
Get | / | 메인페이지
  |   |  
Get | /members | 본인 프로필 보기
Get | /members/all | (어드민 전용) 모든 회원 보기
Patch | /members | 회원 정보 수정하기
Delete | /members | 탈퇴
  |   |  
Post | /reissue | 토큰 재발급
Post | /logout | 로그아웃(리프레쉬 토큰 삭제)
  |   |  
Post | /addresses | 주소 등록
Get | /addresses/{addressId} | 주소 보기
Get | /addresses | 사용자가 등록한 전체 주소 보기
Patch | /addresses/{addressId} | 주소 수정
Delete | /addresses/{addressId} | 주소 삭제
  |   |  
Post | /products | (어드민전용) 상품 글 작성
Get | /products/{productId} | 특정 상품 글 조회
Get | /products | 전체 가져오기(제품만!)
Patch | /products | (어드민 전용) 특정 상품 글 수정
Delete | /products/{productId} | (어드민 전용) 특정 상품 글 삭제
Post | /products/categories | 제품에 카테고리 추가
Patch | /products/categories | 제품에 등록된 카테고리를 수정
Delete | /products/categories/{productCategoryId} | 제품에 등록된 카테고리를 삭제
Post | /products/options | 제품에 옵션을 추가
Patch | /products/options | 제품의 옵션을 수정
Delete | /products/options/{productOptionId} | 제품의 옵션을 삭제
  |   |  
Post | /likes/{productId} | 특정 상품 글 추천
Delete | /likes/{productId} | 추천 취소
  |   |  
Post | /reviews | 특정 상품 글에 리뷰 작성하기
Get | /reviews | 특정 상품 글 전체 리뷰 불러오기
Patch | /reviews | 특정 상품 글 특정 리뷰 수정
Delete | /reviews | 특정 상품 글 특정 리뷰 삭제
Get | /reviews/all | 최근 리뷰 가져오기
Post | /reviews/answers | 리뷰 답변 작성
Get | /reviews/answers/{reviewAnswerId} | 리뷰 답변 가져오기
Patch | /reviews/answers | 리뷰 답변 수정
Delete | /reviews/answers | 리뷰 답변 삭제
  |   |  
Post | /questions | 특정 상품 글에 질문 작성하기
Get | /questions | 특정 상품 글 전체 질문 불러오기
Get | /questions/{questionId} | 특정 상품 글 특정 질문 불러오기
Patch | /questions/ | 특정 상품 글 특정 질문 수정
Delete | /questions/ | 특정 상품 글 특정 질문삭제
Post | /questions/answers | 질문 답변 작성
Get | /questions/answers/{questionAnswerId} | 질문 답변 가져오기
Patch | /questions/answers | 질문 답변 수정
Delete | /questions/answers | 질문 답변 삭제
  |   |  
Post | /orders | 주문하기
Get | /orders/{orderId} | 특정 주문 조회
Patch | /orders | 주문 상태 수정 (어드민이 운송장 넣기, 주문 취소)
Get | /orders/parcel/{waybill-number} | 배송 조회
Delete | /orders/{orderId} | 주문취소 (사용자가)
  |   |  
Post | payment/ready | 결제하기
Post | payment/refund | 환불하기
  |   |  
Get | /carts | 특정 장바구니 가져오기(담겨있는 제품과 함께)
Post | /carts | 장바구니에 추가
Patch | /carts | 장바구니 수정하기
Delete | /carts/{productOptionId} | 장바구니에서 상품 삭제
  |   |  
Get | /recent | 최근 본 상품 목록 보기
Delete | /recent | 최근 본 상품 목록 삭제
  |   |  
Post | /categories | 카테고리 추가
Patch | /categories | 카테고리수정
Delete | /categories/{categoryId} | 카테고리 삭제
Get | /categories | 카테고리 전체 보기
  |   |  
Post | /file/upload | 사진 업로드

<!--EndFragment-->
</body>
</html>