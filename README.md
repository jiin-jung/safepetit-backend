# safepetit-backend

팀 너구리너구리의 서비스 **세이쁘띠(SafePetit)** 백엔드 저장소입니다.  
아이 정보(생년월일·키·성별)와 이미지를 받아 Gemini API로 안전 위험 요소를 분석합니다.

## 기술 스택

- **Language / Build**: Java 21, Gradle
- **Framework**: Spring Boot 4.0.6 (`webmvc`, `webflux`, `data-jpa`, `validation`)
- **Database**: H2 인메모리 DB (`jdbc:h2:mem:testdb`, 임시 배포 설정) · MySQL 드라이버 포함
- **API Docs**: springdoc-openapi 3.0.3 (Swagger UI)
- **Deploy**: Docker, Docker Compose, GitHub Actions (`DEPLOYMENT.md` 참고)

## 환경 변수

| 이름 | 필수 | 기본값 | 설명 |
| --- | --- | --- | --- |
| `GEMINI_API_KEY` | 필수 | - | Gemini API 호출 키 (`gemini.api-key`) |
| `APP_PORT` | 선택 | `8080` | Docker Compose 외부 노출 포트 |
| `SPRING_PROFILES_ACTIVE` | 선택 | `prod` | Spring 활성 프로필 (`application-local.yml`, `application-prod.yml`) |
| `DOCKER_IMAGE` | 선택 | `safepetit/safepetit:latest` | Docker Compose에서 사용할 이미지 |

## 로컬 실행

```bash
export GEMINI_API_KEY=your_api_key
./gradlew bootRun
```

테스트 실행:

```bash
./gradlew test
```

기본 포트는 `8080`이며, 실행 후 Swagger UI는 아래 경로에서 확인할 수 있습니다.

- `http://localhost:8080/swagger-ui/index.html`

## API 요약

### 이미지 안전 분석

- **Endpoint**: `POST /api/analysis` (`multipart/form-data`)
- **업로드 제한**: 파일당 최대 `10MB`, 전체 요청 최대 `12MB`
- **요청 파라미터**
  - `birthDate` (`LocalDate`, `YYYY-MM-DD`) — 아이 생년월일
  - `childHeight` (`Double`) — 아이 키
  - `childGender` (`String`) — 아이 성별
  - `image` (`MultipartFile`) — 분석할 이미지 파일

## 프로젝트 구조

```text
src/main/java/com/study/safepetit
├── SafepetitApplication.java
├── analysis
│   ├── controller/AnalysisController.java
│   ├── dto/ (AnalysisRequestDto, AnalysisResponseDto, HazardDto)
│   └── service/GeminiService.java
└── config/ (CorsConfig, OpenApiConfig)
```

## 배포

CI/CD 설정과 EC2 사전 준비, Docker Compose 운영 방법은 [DEPLOYMENT.md](./DEPLOYMENT.md)를 참고해 주세요.
