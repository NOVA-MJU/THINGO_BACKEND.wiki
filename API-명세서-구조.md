## 📘 API 명세서 구조

### 🔗 명세 방식 선택 배경

API 명세서는 보통 `Spring REST Docs` 또는 `Swagger` 중 하나를 선택하여 문서화합니다.

- **REST Docs**  
  테스트 기반 문서화 방식으로 신뢰성이 높지만, 예시(example) 커스터마이징이 제한적이며 설정이 복잡합니다.
- **Swagger**  
  어노테이션 기반으로 명세를 자동화할 수 있지만, 컨트롤러 코드가 간단함에도 어노테이션으로 인한 부가 코드가 많아지는 단점이 있습니다.  

📌 **결론적으로,** 우리는 `Swagger` 기반의 **OpenAPI JSON 분리 방식**을 선택했습니다.  
각 API 명세를 **도메인 별 JSON 파일**로 분리하여 유지보수성과 성능을 개선합니다.

### ⚙️ 환경 설정 (application.yml)

다음과 같이 `application.yml`에서 도메인별 OpenAPI 경로와 명칭을 설정할 수 있습니다:

```yaml
springdoc:
  swagger-ui:
    path: /api/docs
    urls:
      - name: 사용자 인증
        url: /openapi/auth.json
      - name: 게시글 기능
        url: /openapi/community.json
      - name: 학교 생활 정보
        url: /openapi/campus.json
      - name: 검색 기능
        url: /openapi/info.json
      - name: 비즈니스 모델 이외의 API
        url: /openapi/infra.json
```

### 📁 폴더 구조

`resources/openapi` 하위에 각 도메인별 JSON 명세 파일을 다음과 같이 저장합니다:

<p align="center">
  <img src="https://github.com/user-attachments/assets/33dfda6b-114c-4cdd-b13e-62d897de22b0" alt="OpenAPI 폴더 구조" width="200"/>
</p>

### 📂 구성 요약

| 도메인 | 설명 | 파일 경로 |
|--------|------|-----------|
| 사용자 인증 | 로그인/회원가입 등 인증 관련 API | `openapi/auth.json` |
| 게시글 기능 | 커뮤니티/게시판 관련 기능 | `openapi/community.json` |
| 학교 생활 정보 | 공지사항, 식단, 기사 등 명지대 정보 API | `openapi/campus.json` |
| 검색 기능 | 통합 검색 등 | `openapi/info.json` |
| Infra API | 공통 기능, 외부 API 등 기타 API | `openapi/infra.json` |
