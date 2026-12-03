# AX Assessment

**기업의 AI 도입 수준 진단 및 단계별 도입 전략 수립을 위한 프로토타입**

기업의 기술 역량과 업무 현황, 비즈니스 목표를 바탕으로 AI 도입 수준을 진단하고, 기업별 AI 활용 과제와 단계별 도입 로드맵을 제안하는 서비스입니다.

정량적 진단 로직과 LLM 기반 분석을 결합하여 기업의 현황 파악부터 AI 도입 전략 수립까지의 과정을 구현했습니다.

## 프로젝트 배경

기업마다 보유한 데이터, 기술 인프라, 구성원의 AI 활용 역량이 다르기 때문에 동일한 AI 도입 전략을 적용하기는 어렵습니다.

특히 AI 도입 초기에는 다음과 같은 판단이 필요합니다.

- 현재 조직의 기술적 준비 수준은 어느 정도인가?
- 어떤 업무에 AI를 우선적으로 적용할 수 있는가?
- AI 도입에 앞서 확보해야 할 역량과 인프라는 무엇인가?

이러한 판단에 필요한 기업 정보를 구조화하고, 이를 기반으로 진단 결과와 실행 과제를 도출하는 서비스를 개발했습니다.

## 주요 설계

### 1. 기업 진단 데이터 모델링

AI 도입 전략 수립에 필요한 정보를 네 가지 영역으로 구성했습니다.

| 진단 영역 | 수집 데이터 |
| :--- | :--- |
| 기업 현황 | 산업군, 기업 규모, 매출, 비즈니스 모델 |
| 기술 역량 | 데이터 관리, AI 활용, 업무 자동화, 구성원 역량, 인프라 |
| 업무 현황 | 반복 업무, 데이터 활용 문제, 의사결정 지연 등 |
| 비즈니스 목표 | 생산성 향상, 비용 절감, 업무 자동화 등 |

각 영역에서 수집한 정보를 구조화하여 진단 점수 산출과 LLM 분석에 활용합니다.

### 2. AI 도입 수준 산출

기업의 AI 도입 준비 수준을 다섯 가지 지표로 구분하고, 각 지표를 4단계로 평가합니다.

| 평가 지표 | 평가 범위 |
| :--- | :--- |
| Data & Analytics | 수작업 데이터 관리 → AI 활용이 가능한 데이터 환경 |
| AI Adoption | AI 미사용 → 자체 AI 솔루션 활용 |
| Process Automation | 수작업 중심 → AI 기반 자동화 |
| Team Readiness | AI 교육 미실시 → 조직 내 적극적인 AI 활용 |
| Infrastructure | 레거시 시스템 → AI-Native 아키텍처 |

다섯 지표의 평균을 10점 척도로 환산하여 진단 점수를 산출합니다.

```typescript
const scores = Object.values(techStack);

const average =
  scores.reduce((sum, score) => sum + score, 0) / scores.length;

return Math.round(average * 2.5 * 10) / 10;
```

진단 점수는 LLM이 아닌 애플리케이션에서 직접 산출합니다. 동일한 평가 기준과 입력값에 대해서는 일관된 점수를 얻을 수 있도록 구성했습니다.

관련 코드: [Assessment Store](src/lib/stores/assessment.ts)

### 3. 기업별 분석 컨텍스트 구성

사전에 산출한 진단 점수와 기업 정보를 LLM의 분석 컨텍스트로 전달합니다.

단순히 AI 도입 방안을 요청하는 대신 산업군, 기업 규모, 기술 역량, 업무상 문제점과 비즈니스 목표를 함께 전달하여 기업별 상황에 맞는 분석 결과를 생성하도록 구성했습니다.

관련 코드: [Prompt Builder](src/lib/utils/prompt.ts)

### 4. LLM 응답 구조화

LLM의 응답을 자유 형식의 텍스트가 아닌 사전에 정의한 JSON 구조로 생성하도록 요청합니다.

| 응답 영역 | 주요 내용 |
| :--- | :--- |
| Executive Summary | 기업의 AI 도입 현황 및 주요 과제 |
| AI Readiness | 현재 기술 수준 및 AI 적용 가능 영역 |
| Roadmap | 단계별 도입 과제, 예상 비용 및 기대 효과 |
| ROI Projection | 예상 투자 비용 및 투자 회수 기간 |
| Risk Assessment | AI 도입 시 고려해야 할 위험 요소 |
| Quick Wins | 단기간에 적용할 수 있는 AI 활용 과제 |

응답을 파싱한 후 각 분석 영역에 해당하는 UI 컴포넌트로 전달하여 진단 보고서를 구성합니다.

관련 코드: [Response Parser](src/lib/utils/prompt.ts) | [Assessment Types](src/lib/types/assessment.ts)

## 시스템 구성 및 데이터 흐름

```mermaid
flowchart TD
    subgraph INPUT["Assessment Input"]
        A["기업 현황"]
        B["기술 역량"]
        C["업무상 문제점"]
        D["비즈니스 목표"]
    end

    E["Assessment Data Store"]
    F["AI Readiness Score 산출"]
    G["기업별 분석 컨텍스트 구성"]

    A --> E
    B --> E
    C --> E
    D --> E

    E --> F
    E --> G
    F --> G

    subgraph AI["LLM Integration"]
        H["SvelteKit Server API"]
        I["Google Gemini API"]
        J["JSON 응답 파싱"]

        H --> I
        I --> J
    end

    G --> H

    subgraph OUTPUT["Assessment Report"]
        K["종합 진단"]
        L["AI 도입 로드맵"]
        M["예상 투자 효과"]
        N["위험 요소 및 실행 과제"]
    end

    J --> K
    J --> L
    J --> M
    J --> N

    style F fill:#dbe9e0,stroke:#789c88,color:#263e32
    style I fill:#dbe9e0,stroke:#789c88,color:#263e32
```

진단 데이터 수집, 정량적 점수 산출, LLM 기반 분석, 결과 시각화를 각각 분리하여 구현했습니다.

Gemini API는 SvelteKit 서버를 통해 호출하며, API 키가 클라이언트에 노출되지 않도록 구성했습니다.

## 데모 시나리오

산업군별 진단 결과를 확인할 수 있도록 세 가지 데모 데이터를 제공합니다.

| 산업군 | 데모 경로 |
| :--- | :--- |
| 제조업 | `/assessment/results/demo/manufacturing` |
| IT 및 기술 기업 | `/assessment/results/demo/technology` |
| 전문 서비스업 | `/assessment/results/demo/professional` |

데모는 사전에 작성된 데이터를 사용하며, 별도의 LLM API 호출 없이 결과 화면을 확인할 수 있습니다.

## Tech Stack

| | |
| :--- | :--- |
| **Languages** | TypeScript, JavaScript |
| **Framework** | Svelte 5, SvelteKit |
| **AI Integration** | Google Gemini API |
| **State Management** | Svelte Store |
| **Styling** | Tailwind CSS |
| **Build & Deployment** | Vite, Vercel |

## 실행 방법

```bash
git clone https://github.com/bieeeee/ax-assessment.git
cd ax-assessment

npm install
npm run dev
```

브라우저에서 `http://localhost:8080`으로 접속합니다.

LLM 기반 분석 기능을 사용하려면 `.env` 파일에 Gemini API 키를 설정해야 합니다.

```dotenv
GEMINI_API_KEY=your_api_key
```

현재 소스 코드에서 사용 중인 Gemini 1.5 Flash는 지원이 종료된 모델입니다. 실제 분석 기능을 실행하려면 서버 API의 모델을 현재 지원되는 모델로 변경해야 합니다.

## 제약사항 및 개선 방향

현재 프로젝트는 AI 도입 진단 및 전략 수립 과정의 구현 가능성을 검토하기 위한 프로토타입입니다.

- 진단 점수는 자체 정의한 평가 지표와 동일 가중치를 기반으로 산출하며, 외부 기관의 검증을 거친 평가 모델은 아닙니다.
- 산업 평균, 예상 투자 비용 및 ROI는 LLM이 생성한 추정치이며, 실제 산업 통계나 기업 재무 데이터에 근거한 결과는 아닙니다.
- LLM 응답에 대한 JSON 파싱은 구현되어 있으나, 응답 스키마 검증 및 수치 검증은 추가 개선이 필요합니다.

향후 산업별 벤치마크 데이터 연동, 평가 지표 고도화, 정량적 ROI 산출 로직 및 LLM 응답 검증 체계를 추가할 수 있습니다.
