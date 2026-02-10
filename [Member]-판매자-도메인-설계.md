# 🛍️ Seller 도메인 설계

## 1. 테이블 구조

| 컬럼명 | 타입 | 설명 | 예시 |
|------|------|------|------|
| id | Long | 판매자 고유 ID (PK) | 1, 2 |
| member_id | Long | 회원 ID (FK → Member.id) | 1 |
| type | Enum | 판매자 유형 | "INDIVIDUAL", "BUSINESS" |
| seller_name | String | 스토어명 / 판매자명 | "행복한고양이상점" |
| status | Enum | 판매자 상태 | "PENDING", "ACTIVE", "SUSPENDED", "REJECTED" |
| business_number | String | 사업자등록번호 (nullable) | "123-45-67890" |
| business_name | String | 상호명 (nullable) | "행복상점" |
| representative_name | String | 대표자명 (nullable) | "홍길동" |
| business_address | String | 사업장 주소 (nullable) | "서울특별시 강남구 ..." |
| bank_code | Enum | 정산 은행 코드 | "KB", "NH" |
| account_number | String | 정산 계좌번호 | "110-123-456789" |
| account_holder | String | 예금주명 | "홍길동" |
| settlement_agreement | Boolean | 정산 약관 동의 여부 | TRUE |
| agreement_at | LocalDateTime | 정산 약관 동의 시점 | "2026-02-08T10:30:00" |
| approved_at | LocalDateTime | 관리자 승인 시점 | "2026-02-09T09:00:00" |
| created_at | LocalDateTime | 판매자 신청 시점 | "2026-02-08T10:00:00" |
| updated_at | LocalDateTime | 정보 수정 시점 | "2026-02-09T09:10:00" |

---

## 2. 판매자 상태(status) 상세

- **PENDING** → 판매자 신청 완료, 관리자 승인 대기 상태  
- **ACTIVE** → 관리자 승인 완료, 판매 활동 가능 상태  
- **SUSPENDED** → 규정 위반 또는 운영 정책에 따른 판매 정지 상태  
- **REJECTED** → 판매자 신청 반려 상태 (판매 불가)

---

### 📍 상태 전이 상세

| From | To | 이유 | 허용 여부 |
|------|------|------|------|
| PENDING | ACTIVE | 관리자 승인 |  |
| PENDING | REJECTED | 서류 미비 |  |
| ACTIVE | SUSPENDED | 정책 위반 / 운영 제재 |  |
| SUSPENDED | ACTIVE | 제재 해제 |  |
| REJECTED | PENDING | 재신청 |  |
| ACTIVE | PENDING | 승인 취소 개념 없음 | ❌ |
| REJECTED | ACTIVE | 관리자 승인 프로세스 생략 불가 | ❌ |

> ❗ Seller의 상태는 **관리자 개입 없이는 ACTIVE가 될 수 없음**

> ❗ 판매자 등록을 위해 **정산 정책 동의는 필수**

---

## 3. 판매자 유형(type) 상세

- **INDIVIDUAL**  
  - 개인 크리에이터 / 일반 개인 판매자
  - 사업자 정보 nullable 허용
  - 주민/개인 명의 정산 가능

- **BUSINESS**  
  - 브랜드 / 법인 / 사업자 판매자
  - 사업자등록번호 필수
  - 사업자 명의 계좌 필수

---

## 4. Member 도메인과의 관계

- Seller는 **Member에 종속된 Aggregate**
- 하나의 Member는 최대 하나의 Seller만 가질 수 있음
- Member.isSeller = true ↔ Seller ACTIVE 상태

> ❗ Seller 생성은 Member 도메인의 이벤트(MemberSellerApplied 등)를 통해 트리거 가능

---

## 5. 도메인 규칙 (핵심)

- ACTIVE 상태가 아닌 Seller는 상품 등록 ❌
- settlement_agreement = false 인 경우 판매자 등록 불가능
- 개인 사업자가 아닌 BUSINESS 타입은 사업자 정보(nullable인 필드 4개) 필수
- 정산 정보는 **법적 책임의 종착지**이므로 변경 시 이력 관리 필요

---

## 6. 설계 포인트

- 판매자 승인/정지/반려는 **상태 전이로만 표현**
- 판매자 상태는 주문/상품 도메인에서 직접 변경 ❌
- Seller는 **정산의 책임 주체**
- 펀딩 성공 시 정산 대상은 반드시 ACTIVE Seller여야 함
- Member와 Seller를 분리하여 **회원 탈퇴 ≠ 판매자 데이터 즉시 삭제** 구조 유지

---

## 7. MSA 전환 고려 사항

- Seller 도메인은 추후 **Seller Service**로 분리 가능
- 외부 도메인은 SellerId 또는 SellerApi만 참조
- 주요 발행 이벤트:
  - SellerApplied
  - SellerApproved
  - SellerRejected
  - SellerSuspended

---

## 8. 확장 고려 필드 (향후)

- suspension_reason
- suspension_until

---

## 9. 요약

- Seller는 단순한 Member 확장이 아니라 **독립적인 판매 주체**
- 승인 기반 상태 머신이 핵심
- 정산과 법적 책임의 중심 도메인
- 펀딩 이커머스 구조에서 **신뢰의 출발점**