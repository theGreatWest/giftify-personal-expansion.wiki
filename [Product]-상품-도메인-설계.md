# 🛒 Product 도메인 설계

## 1. 테이블 구조

| 컬럼명 | 타입 | 설명 | 예시 |
|--------|------|------|------|
| product_id | Integer | 상품 고유 ID, 1부터 시작 | 1, 2, 3 |
| product_name | String | 상품명 | "Luxury Box", "Leather Wallet" |
| description | String | 상품 설명 | "High quality gift box perfect for any occasion." |
| seller_id | Integer | 판매자 ID (회원 테이블 참조) | 1, 2, 3 |
| status | String | 상품 상태, enum으로 관리 (영어) | "ON_SALE", "PENDING_APPROVAL", "STOPPED", "OUT_OF_STOCK" |
| stock | Integer | 재고 수량 | 0, 10, 50 |
| price | Integer | 판매 가격 (원화, 소수점 없음) | 5000, 12000 |
| category | String | 상품 카테고리 (영어) | "GiftSet", "Accessory", "HomeDecor", "Beauty", "Food" |
| image_url | String | 상품 이미지 URL | "https://kr.freepik.com/free-photo/3d-render-gift-box-black-package-with-pink-bow_36849014.htm" |
| created_at | LocalDateTime | 상품 등록 일시 | "2026-02-08T12:00:00" |
| updated_at | LocalDateTime | 상품 수정 일시 | "2026-02-08T14:30:00" |

## 2. 상태(status) 상세 (Enum)

- ON_SALE → 판매 중  
- PENDING_APPROVAL → 관리자 승인 대기  
- STOPPED → 판매 중지  
- OUT_OF_STOCK → 재고 없음  

## 3. 카테고리(category) 예시

- GiftSet  
- Accessory  
- HomeDecor  
- Beauty  
- Food  

## 4. 설계 포인트

- 상품은 카테고리별 최소 50개, 최대 300개 존재  
- 판매자 ID는 회원 테이블 member_id를 참조  
- 가격은 원화, 소수점 없음  
- 상태, 카테고리는 Enum 관리로 코드 안정성 확보  
- 상품 등록/수정 일시는 LocalDateTime 사용  