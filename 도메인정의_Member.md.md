# 🗂️ Member 도메인 정의

## 1. 개념 개요
`Member`는 MJS 플랫폼의 **사용자 식별·권한·프로필**을 담당하는 핵심 엔티티다.  
- 고유 UUID로 사용자 식별  
- 이메일·비밀번호 기반 인증  
- Role(권한)·Gender(성별) 속성 관리  
- 프로필(닉네임·학과·학번) 수정  
- 비밀번호 암호화 저장 및 변경  

## 2. 엔티티 구조
| 필드명 | 타입 | PK | 제약 | 설명 |
|--------|------|----|------|------|
| id | BIGINT | ✅ | AUTO_INCREMENT | 내부 PK |
| uuid | UUID |  | NOT NULL, UNIQUE | 외부 식별 ID |
| role | ENUM(Role) |  | NOT NULL | USER / ADMIN / DEVELOPER |
| name | VARCHAR(30) |  | NOT NULL | 실명 |
| email | VARCHAR(255) |  | NOT NULL, UNIQUE | 학교 이메일만 허용 |
| password | VARCHAR(255) |  | NOT NULL | bcrypt 해시 |
| gender | ENUM(Gender) |  |  | MALE / FEMALE / OTHERS |
| nickname | VARCHAR(20) |  | UNIQUE | 프로필 닉네임 |
| department | VARCHAR(50) |  |  | 소속 학과 |
| studentNumber | INT |  |  | 학번 |
| createdAt | DATETIME |  |  | BaseEntity |
| updatedAt | DATETIME |  |  | BaseEntity |

## 3. 열거형
```java
public enum Gender { MALE, FEMALE, OTHERS }
public enum Role   { USER, ADMIN, DEVELOPER }
```

## 4. 인덱스·제약
| 이름 | 타입 | 컬럼 | 목적 |
|------|------|------|------|
| PK_member | PK | id | 기본 키 |
| UK_member_email | UNIQUE | email | 이메일 중복 방지 |
| UK_member_uuid | UNIQUE | uuid | 외부 참조 고정 |
| IDX_member_created_at | INDEX | createdAt DESC | 최근 가입자 조회 |
| CHECK_role | CHECK | role IN ('USER','ADMIN','DEVELOPER') | 무결성 |

## 5. 상태 전이
```
[Guest] --(회원가입)--> [Active]
[Active] --(정보수정)--> [Active]
[Active] --(회원탈퇴)--> [Withdrawn]
```
*현재 실제 삭제 방식이지만, 추후 withdrawn 플래그 도입 예정.*

## 6. 불변 조건 (Invariants)
1. 이메일은 `@mju.ac.kr` 도메인, 중복 불가  
2. 비밀번호는 **항상 bcrypt 해시**로 저장  
3. `uuid`는 생성 후 변경 불가  
4. 기본 `role`은 USER  

## 7. Validation 규칙
| 항목 | 규칙 |
|------|------|
| 이메일 | `^[a-zA-Z0-9._%+-]+@mju\.ac\.kr$` |
| 비밀번호 | ① 8자 이상 ② 영문+숫자 ③ 특수문자 1개 이상 |
| 닉네임 | 2~20자, 공백·특수문자 불가 |

## 8. 도메인 이벤트
| 이벤트 | 트리거 | 처리 예시 |
|--------|--------|----------|
| MemberRegisteredEvent | 회원가입 완료 후 | Kafka `member.registered` 발행 → 웰컴 메일 서비스 |

## 9. REST 표현 예시
`GET /api/v1/members/{uuid}`  
```json
{
  "data": {
    "uuid": "e2c7d5aa-0633-4f25-9d2b-a1b8c4a5310e",
    "name": "홍길동",
    "nickname": "길동이",
    "email": "honggildong@mju.ac.kr",
    "role": "USER",
    "gender": "MALE",
    "department": "융합소프트웨어학부",
    "studentNumber": 20241234,
    "createdAt": "2025-07-02T15:20:31Z"
  }
}
```

## 10. 연관 관계
| 도메인 | 관계 | 설명 |
|--------|------|------|
| CommunityBoard | 1:N | `author` FK로 게시글 작성자 참조 |
| Comment | 1:N | 댓글 작성자 |
| CommunityLike | 1:N | 좋아요 주체 |

## 11. 확장 예정 필드
| 필드 | 타입 | 설명 |
|------|------|------|
| withdrawn | BOOLEAN | Soft-delete 전환 시 사용 |
| profileImageUrl | VARCHAR(255) | 프로필 사진 URL |

## 12. 변경 이력
| 버전 | 날짜 | 작성자 | 변경 내용 |
|------|------|--------|-----------|
| 1.0 | 2025-07-02 | 김현빈 | 최초 작성 |
