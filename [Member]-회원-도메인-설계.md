# 👤 Member 도메인 설계

## 1. 테이블 구조

| 컬럼명 | 타입 | 설명 | 예시 |
|--------|------|------|------|
| member_id | Long | 회원 고유 ID, 1~20 | 1, 2, 3 |
| nickname | String | 웹사이트 닉네임 | "happycat", "johnny99" |
| password | String | 암호화된 비밀번호 | "$2a$12$K9X...abc" |
| name | String | 실제 배송용 이름 | "홍길동", "John Smith" |
| email | String | 이메일 주소 | "john@example.com" |
| phone | String | 전화번호 | "010-1234-5678" |
| address | String | 배송지 주소 | "서울특별시 강남구 테헤란로 123" |
| birthDate | Date | 생년월일 | "1990-05-15" |
| status | Enum | 회원 상태, enum으로 관리 | "ACTIVE", "SUSPENDED", "DORMANT", "WITHDRAWN" |
| role | Enum | 회원 권한, Enum (ADMIN / USER) | "USER", "ADMIN" |
| isSeller | Boolean | 판매자 여부 | TRUE, FALSE |
| created_at | LocalDateTime | 회원 가입 일시 | "2026-02-08T12:00:00" |
| updated_at | LocalDateTime | 회원 정보 수정 일시 | "2026-02-08T14:30:00" |

## 2. 상태(status) 상세 (Enum)

- ACTIVE → 정상 회원  
- SUSPENDED → 정지 회원 (규칙 위반으로 관리자에 의해 활동 정지된 회원: N개월)
- DORMANT → 휴면 회원 (마지막으로 로그인한지 1년된 회원)
- WITHDRAWN → 탈퇴 회원 (탈퇴 회원의 정보는 3개월 동안만 유지)

## 3. 역할(role) 상세 (Enum)

- USER → 일반 회원 (구매자 및 판매자 가능)  
- ADMIN → 관리자  

## 4. 설계 포인트

- nickname, email, phone은 고유 값으로 관리  
- 비밀번호는 반드시 암호화(hash) 저장  
- is_seller flag로 판매자 여부를 즉시 확인 가능  
- 판매자 관련 상세 정보(사업자 번호, 상점명 등)는 판매자 테이블에서 관리  
- LocalDateTime으로 가입일/수정일 관리  
- 배송용 name, address, phone 및 주문/연령 확인용 birth_date 포함