# 📚 MJS Wiki Index
> 모든 프로젝트 문서는 GitHub Wiki 내 Markdown(.md) 파일로 관리합니다.  
> 문서군 별로 **폴더(path) 스타일**을 사용해 계층 구조를 유지하며,  
> 각 문서의 세부 규칙‧변경 이력은 하단 “편집 가이드”를 참고하십시오.

---

## 0. 개요(Overview)
- [프로젝트 소개](overview/프로젝트_소개.md)
- [시스템 구성도](overview/시스템_아키텍처.md)
- [용어 사전(Glossary)](overview/용어_사전.md)

## 1. 도메인 정의(Domain)
- [Member](domain/Member.md)
- [Community](domain/Community.md)
- [Department](domain/Department.md)

## 2. 요구사항 명세서(Requirements)
- **기능 요구**  
  - [회원가입](requirements/회원가입.md)
  - [학과별 정보성 서비스](requirements/학과별_정보성_서비스.md)
- **비기능 요구(NFR)**  
  - [성능 & 확장성](requirements/NFR_성능_확장성.md)
  - [보안](requirements/NFR_보안.md)

## 3. Use Case
- [회원가입](usecase/회원가입.md)
- [로그인](usecase/로그인.md)
- [학과별 정보성 서비스](usecase/학과별_정보성_서비스.md)

## 4. 상태 전이(State Diagrams)
- [회원 상태](state/회원_상태.md)
- [게시글 상태](state/게시글_상태.md)

## 5. 기능 정의 목록(Feature List)
- [기능 매트릭스](features/기능_매트릭스.md)

## 6. 예외·오류 정책(Error Handling)
- [공통 오류 코드](error/공통_오류_코드.md)
- [도메인별 예외](error/도메인별_예외.md)

## 7. 테스트 명세(Test Specs)
- [단위 테스트 가이드](test/단위_테스트.md)
- [통합 테스트 시나리오](test/통합_테스트.md)

## 8. 기여 가이드(Contribution)
- [Git 흐름 & 커밋 규칙](contribution/Git_정책.md)
- [코드리뷰 절차](contribution/Code_Review.md)

---

## ✏️ 편집 가이드

1. **파일 위치**   
   - `상위폴더/문서이름.md` 형태로 생성해 주세요.  
   - 파일명이 길 경우 `_` 로 구분(공백 X), 대문자 최소화.

2. **표준 헤더 템플릿** (각 문서 최상단에 삽입)
   ```markdown
   ---
   title: "회원가입 요구사항"
   updated: 2025-07-14
   author: 현빈 김
   ---
