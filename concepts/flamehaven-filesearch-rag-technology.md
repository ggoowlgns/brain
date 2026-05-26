# Flamehaven FileSearch RAG 기술 분석

**분석일:** 2026-04-26
**프로젝트:** [flamehaven01/Flamehaven-Filesearch](https://github.com/flamehaven01/Flamehaven-Filesearch)
**버전:** 1.6.2
**목표:** Self-hosted RAG Search Engine

---

## 📋 개요

Flamehaven FileSearch는 프로덕션 레디한 Self-hosted RAG 검색 엔진입니다. 3분 안에 배포 가능하며, 34가지 파일 형식을 지원하고 다중 LLM(Gemini, OpenAI, Claude, Ollama)을 지원합니다.

### 핵심 특징

- **Zero ML 의존성:** 임베딩 생성에 torch/transformers 불필요
- **Ultra-Fast:** 임베딩 생성 <1ms, 벡터 생성 ML 프레임워크 없음
- **하이브리드 검색:** BM25 + RRF(Reciprocal Rank Fusion)
- **Quality Gate:** 신뢰도 기반 결과 필터링 (PASS/FORGE/INHIBIT)
- **Meta-Learning:** EMA(Exponential Moving Average) 기반 자동 파라미터 튜닝
- **34가지 파일 형식:** PDF, DOCX, XLSX, PPTX, RTF, HTML, CSV, LaTeX, WebVTT, 이미지 등

---

## 🏗️ 아키텍처

### 계층 구조

```
┌─────────────────────────────────────────────────────────────┐
│                    REST API Layer (FastAPI)                  │
│  /api/upload | /api/search | /api/admin | WebSocket Routes │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                      Engine Layer                            │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │ FileParser  │→ │ TextChunker  │→ │ KnowledgeAtom    │  │
│  │ (34 formats)│  │ + ContextExt │  │ (2-level index) │  │
│  └─────────────┘  └──────────────┘  └──────────────────┘  │
│         ↓                  ↓                    ↓           │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │ ParseCache  │  │ DSP v2.0     │  │ BM25 + RRF       │  │
│  │ (mtime)     │  │ Embedding    │  │ Hybrid Search    │  │
│  └─────────────┘  └──────────────┘  └──────────────────┘  │
│                              ↓                    ↓           │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Quality Gate + Meta-Learner              │   │
│  │  (PASS/FORGE/INHIBIT) + (EMA Alpha Adaptation)      │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                      Storage Layer                           │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │   SQLite    │  │ Vector Store │  │   Redis Cache    │  │
│  │ (Metadata)  │  │ (HNSW/Local) │  │   (Optional)     │  │
│  └─────────────┘  └──────────────┘  └──────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                    LLM Provider Layer                        │
│  Gemini (cloud) | Ollama (local) | OpenAI | Anthropic       │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔧 핵심 RAG 기술

### 1. 파일 파싱 (FileParser)

**위치:** `flamehaven_filesearch/engine/file_parser.py`

**특징:**
- 34가지 파일 형식 지원
- BackendRegistry 패턴으로 확장 가능
- mtime 기반 파싱 캐시
- 폴백 체인 (예: PDF → pymupdf → pypdf)

**지원 형식:**
- 문서: PDF, DOCX, DOC, RTF
- 스프레드시트: XLSX
- 프레젠테이션: PPTX
- 웹: HTML
- 데이터: CSV, JSON
- 기술: LaTeX, WebVTT
- 이미지: OCR (pytesseract)
- 텍스트: TXT, MD, 등

**핵심 코드:**
```python
def extract_text(file_path: str, use_cache: bool = False) -> str:
    """파일 확장자 기반으로 백엔드 디스패치 후 텍스트 추출"""
    ext = Path(file_path).suffix.lower()
    backend_cls = _registry.get(ext)
    backend = backend_cls() if backend_cls else PlainTextBackend()
    return backend.extract(file_path)
```

---

### 2. 텍스트 청킹 (TextChunker + KnowledgeAtom)

**위치:** `flamehaven_filesearch/engine/text_chunker.py`, `knowledge_atom.py`

**전략:**
1. **구조 인식 청킹:** Markdown 헤딩 기반 섹션 분할
2. **문단 분할:** 각 섹션 내에서 문단 단위로 분할
3. **토큰 인식 청킹:** max_tokens 기반으로 제어
4. **병합:** 작은 청크를 후속 청크와 병합
5. **슬라이딩 윈도우:** 문장 단위 분할

**KnowledgeAtom 2단계 인덱싱:**
- 파일 레벨: `local://<store>/<enc_abs_path>`
- 청크 레벨: `local://<store>/<enc_abs_path>#c0001`
- Fragment URI로 정밀 검색 가능

**핵심 파라미터:**
```python
max_tokens: int = 512  # 청크당 최대 토큰
min_tokens: int = 64   # 최소 토큰 (병합 기준)
max_chars: int = 800   # KnowledgeAtom 문자 기반 청킹
overlap: int = 120     # 청크 간 오버랩
```

---

### 3. 임베딩 생성 (DSP v2.0 - Gravitas Vectorizer)

**위치:** `flamehaven_filesearch/engine/embedding_generator.py`

**기술: Deterministic Semantic Projection (DSP)**

**특징:**
- **Zero ML 의존성:** torch/transformers 불필요
- **<1ms 생성 시간:** 순수 알고리즘 기반
- **결정론적:** 동일 텍스트 = 동일 벡터
- **언어 인식:** 자동 언어 감지 (CJK 라우팅)
- **하이브리드 특징 추출:** 워드 토큰 + 문자 n-gram

**알고리즘 (SIDRCE):**
1. 텍스트 정규화 (소문자, 공백 축소)
2. 하이브리드 특징 추출
   - 워드 토큰 (가중치: 2.0)
   - 문자 n-gram 3-5 (가중치: 1.0)
3. 서명 해싱 (SHA-256)
   - 인덱스: 첫 4바이트
   - 부호: 다음 4바이트
4. L2 정규화

**핵심 코드:**
```python
def _vectorize_text(self, text: str, lang: str = None) -> Any:
    vector = np.zeros(self.VECTOR_DIM, dtype=np.float32)
    features = self._extract_features(text, lang=lang)

    for feature, weight in features:
        h = hashlib.sha256(feature.encode("utf-8")).digest()
        h_idx = int.from_bytes(h[:4], "big")
        idx = h_idx % self.VECTOR_DIM

        h_sign = int.from_bytes(h[4:8], "big")
        sign = 1.0 if (h_sign % 2 == 0) else -1.0

        vector[idx] += sign * weight

    norm = np.linalg.norm(vector)
    if norm > 1e-10:
        vector = vector / norm
    return vector
```

**성능:**
- 차원: 384
- 캐시: LRU (1024 엔트리)
- 백엔드: NumPy 또는 Pure Python 폴백

---

### 4. 하이브리드 검색 (BM25 + RRF)

**위치:** `flamehaven_filesearch/engine/hybrid_search.py`

**구성요소:**

#### 4.1 BM25
- **파라미터:** k1=1.5, b=0.75
- **토크나이저:** 한국어 (\uac00-\ud7a3) + 영어 + 숫자
- **지연 인덱싱:** 검색 시점에 인덱스 생성

#### 4.2 Reciprocal Rank Fusion (RRF)
- **수식:** `RRF(d) = Σ 1 / (k + rank)` across all result lists
- **파라미터:** k=60
- **결합:** BM25 + 시맨틱 결과

#### 4.3 Alpha 제어
```python
def hybrid_search(
    query: str,
    bm25_index: BM25,
    semantic_results: List[Dict[str, Any]],
    alpha: float = 0.7,  # >=0.5 => semantic-first
    top_k: int = 5,
) -> List[Dict[str, Any]]:
```

**핵심 코드:**
```python
def reciprocal_rank_fusion(
    results_list: List[List[Dict[str, Any]]],
    k: int = 60,
    top_k: int = 5,
) -> List[Dict[str, Any]]:
    rrf: Dict[Any, float] = defaultdict(float)
    first_seen: Dict[Any, Dict] = {}

    for ranked in results_list:
        for rank, item in enumerate(ranked, start=1):
            doc_id = item["id"]
            rrf[doc_id] += 1.0 / (k + rank)
            first_seen.setdefault(doc_id, item)

    fused = sorted(rrf.items(), key=lambda x: x[1], reverse=True)
    return fused[:top_k]
```

---

### 5. Quality Gate (검색 품질 게이트)

**위치:** `flamehaven_filesearch/engine/quality_gate.py`

**기능:** 신뢰도 기반 결과 품질 분류

#### 5.1 신뢰도 계산 (compute_search_confidence)

**알고리즘:** Rank-divergence-gated confidence score

```python
divergence = 1 - |bm25 ∩ semantic| / |bm25 ∪ semantic|  # Jaccard
confidence = raw_score * max(0, 1 - divergence / div_gate)
```

**동작:**
- divergence=0.00 (완전 중복) → factor=1.00 (패널티 없음)
- divergence=0.25 → factor=0.50
- divergence>=0.50 (중복 없음) → factor=0.00 (붕괴)

#### 5.2 품질 분류 (SearchQualityGate)

**임계값:**
- `theta_pass = 0.75`: confidence > 0.75 → **PASS**
- `theta_forge = 0.45`: 0.45 < confidence ≤ 0.75 → **FORGE**
- `confidence ≤ 0.45`: **INHIBIT**

**의미:**
- **PASS:** 결과 그대로 반환
- **FORGE:** 키워드 폴백으로 증강
- **INHIBIT:** low_confidence 플래그

#### 5.3 Meta-Learner (SearchMetaLearner)

**기능:** EMA 기반 BM25/semantic 가중치(alpha) 자동 튜닝

**알고리즘:**
1. 100쿼리마다 수행
2. semantic/hybrid vs keyword 평균 신뢰도 비교
3. 더 나은 성능의 모드로 alpha ±0.1 조정
4. EMA 스무딩 (momentum=0.7)

```python
def recommend_alpha(self, store_name: str, current_alpha: float = 0.5) -> float:
    entries = (self._history.get(store_name) or [])[-100:]

    sem_avg = avg.get("semantic", avg.get("hybrid", current_alpha))
    kw_avg = avg.get("keyword", current_alpha)

    if sem_avg > kw_avg + 0.05:
        target = min(0.8, current_alpha + 0.1)
    elif kw_avg > sem_avg + 0.05:
        target = max(0.2, current_alpha - 0.1)
    else:
        target = current_alpha

    return round(self.momentum * current_alpha + (1.0 - self.momentum) * target, 3)
```

**범위:** [0.2, 0.8]
- alpha → 0.2: 키워드/BM25 우세
- alpha → 0.8: 시맨틱 우세

---

### 6. 컨텍스트 추출 (ContextExtractor)

**위치:** `flamehaven_filesearch/engine/context_extractor.py`

**기능:** 슬라이딩 윈도우로 청크 주변 컨텍스트 추출

**파라미터:**
```python
window_size: int = 1              # 양쪽 청크 수
max_context_chars: int = 2000    # 컨텍스트 최대 길이
include_headings: bool = True     # 헤딩 포함 여부
```

**사용:**
```python
extractor = ContextExtractor()
enriched = extractor.enrich_chunks(chunks)
# enriched[i]["context"] → 주변 텍스트
```

---

### 7. 벡터 스토어 (VectorStore)

**위치:** `flamehaven_filesearch/vector_store.py`

**백엔드:**
1. **Memory (ChronosGrid):** 기본, HNSW 인덱싱
2. **PostgreSQL + pgvector:** 프로덕션, 분산

**기능:**
- **Circuit Breaker:** 연결 실패 시 회로 차단
- **Retry with Backoff:** 지수 백오프 재시도
- **Health Check:** 데이터베이스 상태 확인

**Circuit Breaker:**
```python
class CircuitBreaker:
    failure_threshold: int = 5
    recovery_timeout: float = 60.0
    success_threshold: int = 2

    상태: CLOSED → OPEN → HALF_OPEN → CLOSED
```

**HNSW 파라미터:**
```python
hnsw_m: int = 16
hnsw_ef_construction: int = 100
hnsw_ef_search: int = 50
```

---

### 8. 멀티모달 처리 (Multimodal)

**위치:** `flamehaven_filesearch/multimodal.py`, `embedding_generator.py`

**기능:**
- 텍스트 + 이미지 결합 검색
- 가중치 기반 벡터 결합

```python
def generate_multimodal(
    self,
    text: str,
    image_bytes: Optional[bytes],
    text_weight: float,
    image_weight: float,
) -> Any:
    text_vector = self.generate(text)
    image_vector = self.generate_image_bytes(image_bytes)

    combined = (text_vector * text_weight) + (image_vector * image_weight)
    return combined / norm(combined)
```

---

## 🎯 검색 파이프라인

### 전체 흐름

```
1. 사용자 쿼리 입력
   ↓
2. IntentRefiner로 쿼리 최적화
   ↓
3. BM25 검색 (키워드)
   ↓
4. 시맨틱 검색 (벡터 유사도)
   ↓
5. RRF로 결과 결합
   ↓
6. 신뢰도 계산 (Jaccard divergence)
   ↓
7. Quality Gate 분류
   - PASS: 결과 반환
   - FORGE: 키워드 폴백 추가
   - INHIBIT: low_confidence 플래그
   ↓
8. Meta-Learner에 기록 (100쿼리마다 alpha 튜닝)
   ↓
9. LLM으로 답변 생성
   ↓
10. 결과 반환 (소스 추적 포함)
```

---

## 📊 성능 지표

### 벤치마크 (Apple M1 Mac, 16GB RAM, 500 PDFs ~2GB)

| 메트릭 | 값 | 비고 |
|--------|-----|------|
| 벡터 생성 | <1ms | DSP v2.0, zero-ML |
| 메모리 사용량 | 75% 감소 | Int8 양자화 |
| 메타데이터 크기 | 90% 감소 | Gravitas-Pack 압축 |
| Health Check | 8ms | |
| 검색 (캐시 히트) | 9ms | |
| 검색 (캐시 미스) | 1,250ms | Gemini API 호출 포함 |
| 배치 검색 (10) | 2,500ms | 병렬 처리 |
| 업로드 (50MB) | 3,200ms | 인덱싱 포함 |
| 콜드 스타트 | 3초 | Docker 컨테이너 |

---

## 🔐 보안

### 기능
- ✅ **API Key Hashing:** SHA256 + salt
- ✅ **Rate Limiting:** 키당 할당량 (기본 100/분)
- ✅ **Permission System:** 세분화된 접근 제어
- ✅ **Audit Logging:** 완전한 요청 기록
- ✅ **OWASP Headers:** 보안 헤더 기본 활성화
- ✅ **Input Validation:** 엄격한 파일 타입/크기 검사

---

## 🚀 배포 옵션

### 1. Docker (추천)

```bash
# Gemini (cloud)
docker run -d -p 8000:8000 \
  -e GEMINI_API_KEY="your_key" \
  -e FLAMEHAVEN_ADMIN_KEY="secure_admin_password" \
  -v $(pwd)/data:/app/data \
  flamehaven-filesearch:1.6.1

# Ollama (fully local)
docker run -d -p 8000:8000 \
  -e LLM_PROVIDER=ollama \
  -e LOCAL_MODEL=gemma4:27b \
  -e OLLAMA_BASE_URL=http://host.docker.internal:11434 \
  flamehaven-filesearch:1.6.1
```

### 2. Python SDK

```python
from flamehaven_filesearch import FlamehavenFileSearch, FileSearchConfig

config = FileSearchConfig(google_api_key="your_gemini_key")
fs = FlamehavenFileSearch(config)

fs.upload_file("company_handbook.pdf", store="docs")
result = fs.search("What is our remote work policy?", store="docs")
```

### 3. REST API

```bash
# 문서 업로드
curl -X POST http://localhost:8000/api/upload/single \
  -H "Authorization: Bearer sk_live_abc123..." \
  -F "file=@document.pdf" \
  -F "store=my_docs"

# 검색
curl -X POST http://localhost:8000/api/search \
  -H "Authorization: Bearer sk_live_abc123..." \
  -H "Content-Type: application/json" \
  -d '{
    "query": "What are the main findings?",
    "store": "my_docs",
    "search_mode": "hybrid"
  }'
```

---

## 🎓 핵심 학습 포인트

### 1. Zero-ML 임베딩 (DSP v2.0)

**장점:**
- 모델 다운로드 불필요
- <1ms 생성 시간
- 결정론적 (재현 가능)
- 배포 간단

**적용 가능성:**
- 로컬 RAG 시스템
- 프라이버시 중심 애플리케이션
- 리소스 제한 환경

### 2. Quality Gate + Meta-Learner

**장점:**
- 자동 품질 관리
- 지속적인 개선
- 데이터 기반 튜닝

**적용 가능성:**
- 검색 시스템 최적화
- 사용자 피드백 루프
- A/B 테스트 자동화

### 3. BM25 + RRF 하이브리드

**장점:**
- 키워드 + 시맨틱 장점 결합
- Alpha로 밸런스 조절
- Meta-Learner로 자동 튜닝

**적용 가능성:**
- 기업 검색 엔진
- 문서 관리 시스템
- 지식 베이스

### 4. KnowledgeAtom 2단계 인덱싱

**장점:**
- 정밀한 청크 수준 검색
- Fragment URI로 소스 추적
- 슬라이딩 윈도우 컨텍스트

**적용 가능성:**
- RAG 시스템
- 문서 요약
- 질의응답 시스템

### 5. BackendRegistry 패턴

**장점:**
- 새 형식 쉽게 추가
- 폴백 체인 지원
- 테스트 용이

**적용 가능성:**
- 파일 처리 시스템
- 파서 아키텍처
- 플러그인 시스템

---

## 📝 적용 가이드

### 프로젝트에 적용하기 위한 체크리스트

#### 1. 임베딩 전략
- [ ] DSP v2.0 도입 고려 (zero-ML 옵션)
- [ ] 또는 기존 임베딩 모델 유지
- [ ] 캐시 전략 수립 (LRU, 크기, TTL)

#### 2. 검색 전략
- [ ] BM25 + RRF 하이브리드 도입
- [ ] Alpha 파라미터 튜닝 (기본 0.7)
- [ ] 한국어 토크나이저 확인

#### 3. 품질 관리
- [ ] Quality Gate 도입
- [ ] 신뢰도 계산 로직 구현
- [ ] Meta-Learner로 지속적 튜닝

#### 4. 청킹 전략
- [ ] 구조 인식 청킹 (Markdown 헤딩)
- [ ] 토큰 기반 크기 제어
- [ ] KnowledgeAtom 2단계 인덱싱

#### 5. 컨텍스트 추출
- [ ] 슬라이딩 윈도우 도입
- [ ] 헤딩 계층 포함
- [ ] 최대 길이 제한

#### 6. 저장소
- [ ] 벡터 스토어 선택 (Memory vs PostgreSQL)
- [ ] HNSW 파라미터 튜닝
- [ ] Circuit Breaker 도입

#### 7. 보안
- [ ] API Key Hashing (SHA256 + salt)
- [ ] Rate Limiting
- [ ] Input Validation

#### 8. 성능
- [ ] 파싱 캐시 (mtime 기반)
- [ ] Redis 분산 캐시 (선택)
- [ ] 벤치마크 수행

---

## 🔍 추가 분석 필요 사항

### 1. IntentRefiner
- 쿼리 최적화 알고리즘
- 사용자 의도 파악

### 2. ChronosGrid
- HNSW 인덱싱 구현
- 벡터 검색 최적화

### 3. GravitasPacker
- 메타데이터 압축
- 90% 크기 감소 원리

### 4. LLM 통합
- Gemini, OpenAI, Claude, Ollama 연동
- Provider-RAG 모드

### 5. 프레임워크 통합
- LangChain, LlamaIndex, Haystack, CrewAI 어댑터

---

## 📚 참고 문서

- [Flamehaven FileSearch GitHub](https://github.com/flamehaven01/Flamehaven-Filesearch)
- [Document Parsing Wiki](docs/wiki/Document_Parsing.md)
- [Hybrid Search Wiki](docs/wiki/Hybrid_Search.md)
- [Architecture Wiki](docs/wiki/Architecture.md)
- [API Reference](docs/wiki/API_Reference.md)

---

## 🙏 기여자

이 분석은 Flamehaven FileSearch 프로젝트의 오픈 소스 코드를 기반으로 작성되었습니다.

---

**분석 완료:** 2026-04-26
**버전:** 1.6.2
**라이선스:** MIT
