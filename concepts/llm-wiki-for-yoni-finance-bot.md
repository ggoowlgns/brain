# LLM Wiki for Yoni Finance Bot

> Yoni Finance Bot 프로젝트에 대한 LLM Wiki (GBrain) 활용 전략. 프로젝트 지식을 구조화된 wiki로 관리하는 방법론.

## What This Is

Yoni Finance Bot 프로젝트의 모든 지식을 GBrain을 사용하여 구조화된 wiki로 관리하는 시스템입니다. 이것은 단순한 문서 저장소가 아니라, 에이전트가 자동으로 유지 관리하는 살아있는 지식 기반입니다.

## Why This Matters

1. **지식 복합화**: 모든 상호작용이 brain에 기록되어 시간이 지날수록 더 풍부해집니다
2. **자동 유지관리**: 에이전트가 새로운 정보를 자동으로 brain에 추가합니다
3. **컨텍스트 보존**: 과거의 결정, 토론, 학습이 보존됩니다
4. **빠른 검색**: 필요한 정보를 즉시 찾을 수 있습니다
5. **자동 연결**: 관련 페이지들이 자동으로 연결됩니다

## Core Principles

### 1. Every Piece of Knowledge Has a Primary Home

모든 지식은 정확히 한 곳에 저장됩니다 (MECE 디렉토리 구조):
- **Trading 전략**: `concepts/trading-strategies.md`
- **기술적 분석**: `concepts/technical-analysis.md`
- **시장 데이터**: `concepts/market-data.md`
- **프로젝트 로그**: `projects/yoni-finance-bot.md` (Timeline)

### 2. Compiled Truth + Timeline

모든 페이지는 두 레이어로 구성됩니다:

**Above the line — Compiled Truth**: 항상 최신 상태
- 현재 상태 요약
- 주요 결정 사항
- 열린 스레드 (Open Threads)

**Below the line — Timeline**: 증거 로그
- 날짜별 이벤트
- 출처와 함께 기록
- 절대 다시 쓰지 않음 (Append-only)

### 3. Enrichment Fires on Every Signal

모든 새로운 정보가 brain에 추가됩니다:
- 트레이딩 전략 토론
- 기술적 분석 결과
- 시장 데이터 관찰
- 코드 리뷰 의견
- 배운 교훈

## Directory Structure for Yoni Finance Bot

```
brain/
├── projects/
│   └── yoni-finance-bot.md           # 프로젝트 메인 페이지
├── concepts/
│   ├── trading-strategies.md         # 트레이딩 전략
│   ├── technical-analysis.md         # 기술적 분석 지표
│   ├── market-data.md                # 시장 데이터 처리
│   ├── risk-management.md            # 리스크 관리
│   └── high-frequency-trading.md     # 고빈도 트레이딩 개념
├── meetings/
│   └── 2026-04-26-llm-wiki-setup.md  # 관련 미팅 로그
└── ideas/
    └── future-improvements.md        # 향후 개선 아이디어
```

## How to Use

### Daily Operations

1. **새로운 트레이딩 아이디어**: `concepts/trading-strategies.md`의 Open Threads에 추가
2. **기술적 분석 결과**: `concepts/technical-analysis.md`의 Timeline에 기록
3. **시장 관찰**: `concepts/market-data.md`에 추가
4. **배운 교훈**: `projects/yoni-finance-bot.md`의 Timeline에 기록

### When Researching

에이전트는 항상 brain을 먼저 확인합니다:
- "이 전략에 대해 무엇을 알고 있나?" → brain 검색
- "이전에 비슷한 시장 상황이 있었나?" → brain 쿼리
- "어떤 기술적 분석 지표가 효과적이었나?" → brain 검색

### When Making Decisions

1. 먼저 brain에서 관련 컨텍스트 확인
2. 새로운 결정사항을 Compiled Truth에 기록
3. Timeline에 결정 배경 추가
4. 관련 페이지 자동 연결 (back-links)

## Auto-Wiring

다음 작업들이 자동으로 발생합니다:
- 새로운 페이지 생성 시 자동 연결
- 페이지 업데이트 시 관련 페이지 백링크
- 동기화 (15분마다 자동 sync)
- 임베딩 (quota 허용 시)

## Example: Adding a New Trading Strategy

1. **기존 전략 확인**: `gbrain search "RSI strategy"`
2. **새 전략 추가**:
   ```markdown
   ## Open Threads
   - **[2026-04-26]** 새로운 RSI+MACD 복합 전략 실험 중
     - RSI 과매수/과매도 + MACD 골든크로스 결합
     - 백테스팅 필요
     - [Source: 토론, 2026-04-26]
   ```
3. **자동 동기화**: 15분 내에 brain에 반영

## Benefits for Yoni Finance Bot

1. **지식 축적**: 모든 트레이딩 경험이 누적됩니다
2. **패턴 인식**: 과거의 성공/실패 패턴을 쉽게 찾을 수 있습니다
3. **팀 협업**: 모든 팀원이 동일한 지식 기반을 공유합니다
4. **지속적 개선**: 매번의 거래가 다음 거래의 지식이 됩니다
5. **자동화된 학습**: 에이전트가 자동으로 지식을 구조화합니다

## Next Steps

1. **핵심 개념 페이지 생성**: trading-strategies, technical-analysis, risk-management
2. **기존 지식 import**: 과거의 트레이딩 로그, 분석 결과
3. **워크플로우 통합**: 일상적인 트레이딩 작업과 brain 연동
4. **주기적 리뷰**: 매주 brain 컨텐츠 검토 및 개선

---

## Timeline
- **2026-04-26** | [Source: User request, 2026-04-26] — llm-wiki 개념 활용 문서 시작 요청. Yoni Finance Bot 프로젝트 페이지와 LLM Wiki 활용 전략 문서 생성.
