# FBT Yonilum RAG 개선 프로젝트

**프로젝트 시작일:** 2026-04-26
**목표:** Flamehaven FileSearch RAG 기술을 fbt-yonilum(yoni-finance-bot) 프로젝트에 적용하여 RAG 기능 개선

---

## 📋 개요

fbt-yonilum 프로젝트의 RAG(Retrieval-Augmented Generation) 기능을 개선하기 위해 Flamehaven FileSearch의 RAG 기술을 적용하는 프로젝트입니다.

### 현재 RAG 구조
- **Parent-Child 청킹 전략**: Parent Chunk (~2000자) → MongoDB, Child Chunk (~400자) → Qdrant
- **하이브리드 검색**: Dense (OpenAI) + Sparse (BM25) → RRF Fusion
- **벡터 DB**: Qdrant (localhost:6333)
- **임베딩**: OpenAI text-embedding-3-large (3072차원)

---

## 🎯 적용할 Flamehaven RAG 기술

### 1. Quality Gate + Meta-Learner
- **신뢰도 기반 결과 필터링**: PASS/FORGE/INHIBIT 판정
- **Jaccard divergence 기반 신뢰도 계산**
- **EMA(Exponential Moving Average) 기반 자동 파라미터 튜닝**

### 2. 슬라이딩 윈도우 컨텍스트 추출
- 청크 주변 컨텍스트 추출 (window_size=1)
- 헤딩 계층 포함 (마크다운 ## 패턴)
- 최대 컨텍스트 길이 제한 (2000자)

### 3. Circuit Breaker 패턴
- QdrantVectorStore에 회로 차단기 추가
- 연결 실패 시 자동 회로 차단
- 지수 백오프 재시도
- 상태 전환: CLOSED → OPEN → HALF_OPEN

### 4. BM25 + RRF 개선
- RRF 파라미터 튜닝 (k=60)
- Alpha 제어 개선 (0.2~0.8 범위)
- Meta-Learner와 연동

---

## 📂 파일 구조

### 기존 파일
```
src/main/kotlin/com/yoni/financebot/service/knowledge/
├── QdrantVectorStore.kt
├── EmbeddingService.kt
├── KnowledgeIngestService.kt
├── ContentChunker.kt
├── BM25Vectorizer.kt
├── YouTubeKnowledgeParser.kt
├── BlogKnowledgeParser.kt
└── PdfKnowledgeParser.kt
```

### 추가 파일 (계획)
```
src/main/kotlin/com/yoni/financebot/service/knowledge/
├── ConfidenceCalculator.kt          # Jaccard divergence 기반 신뢰도
├── SearchQualityGate.kt             # PASS/FORGE/INHIBIT 판정
├── SearchMetaLearner.kt             # EMA 기반 파라미터 튜닝
├── ContextExtractor.kt              # 슬라이딩 윈도우 컨텍스트 추출
└── SearchResult.kt                  # 신뢰도 포함 결과 모델
```

---

## 🔄 진행 상황

### ✅ 1단계: TC 의존성 추가 (완료)
- build.gradle.kts에 Testcontainers 의존성 추가
  - `testImplementation("org.testcontainers:testcontainers:1.19.8")`
  - `testImplementation("org.testcontainers:mongodb:1.19.8")`
- MongoDB 컨테이너 지원 완료
- Qdrant는 공식 모듈 없음 → GenericContainer로 별도 처리 예정

### ⏳ 2단계: Quality Gate + Meta-Learner 구현 (진행 중)
- ConfidenceCalculator.kt 생성 중
- SearchQualityGate.kt 생성 중
- SearchMetaLearner.kt 생성 중
- SearchResult.kt 생성 중

### ⏳ 3단계: ContextExtractor 구현 (대기 중)
- 슬라이딩 윈도우 컨텍스트 추출 로직 구현
- 헤딩 계층 포함 기능 구현
- 최대 길이 제한 (2000자) 적용

### ⏳ 4단계: Circuit Breaker 패턴 적용 (대기 중)
- QdrantVectorStore에 회로 차단기 추가
- Resilience4j 활용
- 상태 전환 로직 구현

### ⏳ 5단계: BM25+RRF 개선 (대기 중)
- RRF 파라미터 튜닝 (k=60)
- Alpha 제어 개선 (0.2~0.8 범위)
- Meta-Learner와 연동

### ⏳ 6단계: 테스트 코드 작성 (대기 중)
- ConfidenceCalculatorTest.kt
- SearchQualityGateTest.kt
- SearchMetaLearnerTest.kt
- ContextExtractorTest.kt
- QdrantCircuitBreakerTest.kt
- RAGIntegrationTest.kt (TC 활용)

---

## 🔗 관련 문서

### Brain 내 문서
- **[flamehaven-filesearch-rag-technology.md](../concepts/flamehaven-filesearch-rag-technology.md)** - Flamehaven RAG 기술 분석
- **[llm-wiki-for-yoni-finance-bot.md](../concepts/llm-wiki-for-yoni-finance-bot.md)** - LLM Wiki 활용 전략
- **[trading-lessons-learned.md](../concepts/trading-lessons-learned.md)** - 트레이딩 교훈

### 프로젝트 내 문서
- `~/Projects/yoni-finance-bot/README.md` - 프로젝트 개요
- `~/Projects/yoni-finance-bot/CLAUDE.md` - Claude Code 설정

---

## 📝 기술 스택

### Backend
- **Framework**: Spring Boot 3.3.6
- **Language**: Kotlin 1.9.22
- **Build Tool**: Gradle 8.5

### RAG 관련
- **Vector DB**: Qdrant (localhost:6333)
- **Embedding**: OpenAI text-embedding-3-large (3072차원)
- **Document DB**: MongoDB 7.0
- **Search**: BM25 + RRF Fusion

### 테스트
- **Framework**: JUnit 5 + MockK + AssertJ
- **Integration**: Testcontainers 1.19.8
- **Containers**: MongoDB 7.0, Qdrant (GenericContainer)

---

## 🎓 학습 포인트

### Quality Gate
- 신뢰도 기반 결과 품질 분류
- PASS/FORGE/INHIBIT 3단계 판정
- Jaccard divergence 기반 신뢰도 계산

### Meta-Learning
- EMA 기반 자동 파라미터 튜닝
- 100쿼리마다 수행
- BM25 vs semantic 가중치 자동 조정

### Circuit Breaker
- 연결 실패 시 자동 회로 차단
- 지수 백오프 재시도
- 상태 전환: CLOSED → OPEN → HALF_OPEN

---

## 📊 진행률

| 단계 | 작업 | 상태 |
|------|------|------|
| 1 | TC 의존성 추가 | ✅ 완료 |
| 2 | Quality Gate + Meta-Learner | ⏳ 진행 중 |
| 3 | ContextExtractor | ⏳ 대기 |
| 4 | Circuit Breaker | ⏳ 대기 |
| 5 | BM25+RRF 개선 | ⏳ 대기 |
| 6 | 테스트 코드 | ⏳ 대기 |

---

## 🔧 환경 설정

### 필수 환경 변수
```bash
OPENAI_API_KEY=sk-proj-...
MONGODB_USERNAME=jhpark
MONGODB_PASSWORD=jhparknuc1!
MONGODB_DATABASE=fbt_yonilum
QDRANT_HOST=localhost
QDRANT_PORT=6333
```

### Docker Compose
```bash
# MongoDB, Redis, Qdrant 시작
docker-compose up -d mongodb redis qdrant
```

---

## 📅 타임라인

### 2026-04-26
- 프로젝트 시작
- Flamehaven RAG 기술 분석
- 1단계 완료: TC 의존성 추가
- 2단계 진행 중: Quality Gate + Meta-Learner 구현

---

## 🙏 참고

이 프로젝트는 Flamehaven FileSearch 프로젝트의 오픈 소스 코드를 기반으로 작업되었습니다.
- [Flamehaven FileSearch GitHub](https://github.com/flamehaven01/Flamehaven-Filesearch)

---

**마지막 업데이트:** 2026-04-26
**상태:** 진행 중
