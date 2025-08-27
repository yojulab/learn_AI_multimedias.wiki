- slide : [Runway Gen-4 활용법](https://www.genspark.ai/agents?id=69a9d9db-9c80-4cb9-8257-d75d772e5d6a), [from NotebookLM](https://notebooklm.google.com/notebook/24ddec02-0a03-4d5c-b513-cff1872940c0)

## 1. Runway 개요

```mermaid
graph TD
    A[Runway] --> B[텍스트-영상]
    A --> C[이미지-영상]
    A --> D[텍스트-이미지]
    A --> E[오디오 생성]
    A --> F[영상 편집]
```

**Runway란?**
- "단 한 줄의 텍스트로 나만의 영화를 만들 수 있는" 올인원 생성형 AI 플랫폼
- Gen-4 모델: 현실적인 움직임과 영화 같은 고품질 영상 생성

## 2. 주요 기능

| 기능 | 설명 |
|------|------|
| Generate Videos | 텍스트/이미지 → 영상 생성 |
| Animate Characters | 사용자 동작 캡처 → AI 캐릭터 움직임 |
| Generate Images | 텍스트 → 고품질 이미지 |
| Generate Audio | 텍스트 → 배경음악/음향효과 |
| Lip Sync Video | 영상 속 인물 입술 동기화 |
| Remove Background | 배경 제거 |

## 3. 대시보드 구성

```mermaid
graph LR
    A[좌측 메뉴] --> B[Home]
    A --> C[Sessions]
    A --> D[RunwayWatch]
    A --> E[Private/Shared]
    
    F[하단 생성 도구] --> G[New Session]
    F --> H[Generate Videos]
    F --> I[Generate Images]
    F --> J[All Tools]
```

## 4. 요금제 및 크레딧

| 플랜 | 월간 비용 | 크레딧 | 주요 특징 |
|------|-----------|--------|-----------|
| **Free** | $0 | 125 | 소규모 체험용 |
| **Standard** | $15 | 625 | 워터마크 제거 |
| **Pro** | $35 | 2,250 | 대규모 프로젝트 |
| **Unlimited** | $95 | 2,250 | 탐색 모드 무제한 |
| **Enterprise** | $2,000/년 | - | 기업용 |

**크레딧 소모량:**
- Gen-4 모델: 초당 12 크레딧
- Gen-4 Turbo: 초당 5 크레딧

## 5. 사용 팁

```mermaid
flowchart TD
    A[시작] --> B[Gen-4 Turbo로 테스트]
    B --> C{만족스러운가?}
    C -->|아니오| D[프롬프트 수정]
    D --> B
    C -->|예| E[Gen-4로 최종 생성]
    E --> F[완성]
```

**권장 사용법:**
1. 무료 크레딧으로 사용법 학습
2. Gen-4 Turbo로 테스트 후 Gen-4로 최종 생성
3. 상세한 텍스트 프롬프트 작성 중요
