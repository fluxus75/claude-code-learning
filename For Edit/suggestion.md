# HTML 콘텐츠 개선 제안 및 상세 예시 추가

**작성일:** 2025년 12월 29일
**목적:** HTML 가이드의 교육적 가치를 높이기 위한 구체적 예시 및 실전 시나리오 추가

---

## 1. Skills 섹션 개선 (Section 06)

### 1.1 실제 프로덕션 Skill 예시 추가

**현재 상태:**
HTML에는 "markdown-to-html", "RESTful API 설계", "데이터베이스 성능 최적화" 등의 개념적 예시만 포함

**개선 제안:**
원본 MD에서 제공하는 **실제 작동하는 Skill 예시** 추가

#### 예시 1: Data Warehouse SQL Skill

```yaml
---
name: sql-analysis
description: Use when analyzing business data: revenue, ARR, customer segments, product usage, or sales pipeline. Provides table schemas, metric definitions, required filters, and query patterns specific to ACME's data warehouse.
---

# Data Warehouse SQL Analysis Skill

## Quick Start Workflow

When a user asks for data analysis:

1. **Clarify the request**
   - What time period? (default to current year if unspecified)
   - Which customer segment? (clarify "customers" - accounts or organizations?)
   - What business decision will this inform?

2. **Check for existing dashboards**
   - Look in `references/dashboards.md` for pre-built reports
   - If a dashboard exists, direct them there first

3. **Identify the data source**
   - Prefer aggregated tables over raw event data
   - Verify table has required columns before querying

4. **Execute the analysis**
   - Apply required filters (exclude test accounts, etc.)
   - Validate results against known benchmarks

## Standard Query Filters

For all revenue queries:
- Always exclude test accounts: `WHERE account != 'Test'`
- Always use complete periods: `WHERE month <= DATE_TRUNC(CURRENT_DATE(), MONTH)`

## ARR Calculations

- Monthly to ARR: `monthly_revenue * 12`
- 7-day run rate: `rolling_7d * 52`

## Knowledge Base

For detailed table schemas and query patterns, see:
- **Revenue & Finance** → `references/finance.md`
- **Product Usage** → `references/product.md`
- **Sales & Pipeline** → `references/sales.md`
- **Customer Success** → `references/customers.md`
```

**추가할 설명 박스:**
```html
<div class="tip-box">
    <strong>💡 Progressive Disclosure의 힘</strong>
    이 Skill은 약 200 단어의 핵심 workflow만 SKILL.md에 포함하고,
    수천 단어의 테이블 스키마와 쿼리 패턴은 references/ 폴더에 분리했습니다.
    Claude는 "작년 revenue를 분석해줘"라는 요청이 들어올 때만
    references/finance.md를 로드하므로, context window를 효율적으로 사용합니다.
</div>
```

#### 예시 2: Frontend Design Skill (완전판)

현재 section-06에는 frontend skill이 누락되어 있습니다. 다음 예시 추가 권장:

```yaml
---
name: frontend-design
description: Create distinctive, production-grade frontend interfaces with high design quality. Use this skill when the user asks to build web components, pages, or applications. Generates creative, polished code that avoids generic AI aesthetics.
---

# Frontend Design Skill

## Design Thinking

Before coding, understand the context and commit to a BOLD aesthetic direction:

- **Purpose**: What problem does this interface solve? Who uses it?
- **Tone**: Pick an extreme: brutally minimal, maximalist chaos, retro-futuristic,
  organic/natural, luxury/refined, playful/toy-like, editorial/magazine,
  brutalist/raw, art deco/geometric, soft/pastel, industrial/utilitarian
- **Constraints**: Technical requirements (framework, performance, accessibility)
- **Differentiation**: What makes this UNFORGETTABLE?

## Frontend Aesthetics Guidelines

Focus on:

- **Typography**: Avoid generic fonts like Arial and Inter. Use distinctive choices:
  JetBrains Mono, Playfair Display, IBM Plex, Bricolage Grotesque

- **Color & Theme**: Commit to a cohesive aesthetic. Use CSS variables for consistency.
  Dominant colors with sharp accents outperform timid palettes.

- **Motion**: Use animations for effects and micro-interactions. One well-orchestrated
  page load with staggered reveals creates more delight than scattered micro-interactions.

- **Backgrounds**: Create atmosphere and depth. Layer CSS gradients, use geometric
  patterns, or add contextual effects that match the overall aesthetic.

NEVER use:
- Overused fonts (Inter, Roboto, Arial)
- Purple gradients on white backgrounds
- Cookie-cutter designs
```

**추가할 비교 예시:**
```html
<div class="example-box">
    <div class="example-title">❌ Generic AI Output (Without Skill)</div>
    <div class="code-block"><code>/* 전형적인 AI 생성 스타일 */
body {
  font-family: Inter, sans-serif;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: #333;
}

.button {
  background: #667eea;
  border-radius: 8px;
  padding: 12px 24px;
}</code></div>
</div>

<div class="example-box">
    <div class="example-title">✅ Distinctive Output (With Frontend Design Skill)</div>
    <div class="code-block"><code>/* Editorial, 고급스러운 디자인 */
:root {
  --dark-slate: #1a1a2e;
  --warm-beige: #f4e8d8;
  --copper: #b87333;
  --deep-teal: #0f4c5c;
}

body {
  font-family: 'Crimson Pro', Georgia, serif;
  background: var(--warm-beige);
  color: var(--dark-slate);
}

h1 {
  font-family: 'Playfair Display', serif;
  font-weight: 800;
  font-size: clamp(2.5rem, 5vw, 4rem);
  letter-spacing: -0.02em;
  line-height: 1.1;
}

.button {
  background: var(--copper);
  border: 2px solid var(--dark-slate);
  border-radius: 0;
  padding: 16px 32px;
  font-family: 'Space Grotesk', monospace;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.button:hover {
  transform: translateY(-2px);
  box-shadow: 8px 8px 0 var(--dark-slate);
}</code></div>
</div>
```

---

### 1.2 Skill 생성 과정 단계별 예시

**현재:** 추상적인 6단계 프로세스만 설명

**개선:** 실제 "회사 데이터베이스 쿼리 Skill" 만들기 전 과정을 따라하기 예시로 추가

```html
<div class="section">
    <h2>🎯 실전 예시: 회사 데이터베이스 Skill 만들기</h2>

    <h3>배경 상황</h3>
    <p>당신은 스타트업의 데이터 분석가입니다. 매주 CEO가 "지난달 매출은?", "신규 고객 수는?" 같은 질문을 하는데,
    매번 같은 SQL 쿼리를 설명하느라 시간을 낭비합니다. 이를 Skill로 만들어 자동화하기로 결정했습니다.</p>

    <h3>1단계: Skill 계획</h3>
    <div class="code-block"><code># 질문 리스트
✅ 여러 프로젝트에서 반복되는가?
   → YES (분석 리포트, 대시보드, ad-hoc 쿼리 모두 해당)

✅ 팀의 특수한 규칙인가?
   → YES (우리만의 테이블 구조, 매출 계산 방식)

✅ 자동화 가치가 있는가?
   → YES (주 5회 이상 반복, 매번 20분 소요)</code></div>

    <h3>2단계: Claude와 함께 지식 추출</h3>
    <p>Claude Code 세션을 시작하고 대화로 진행:</p>
    <div class="code-block"><code>You: "회사 데이터베이스 쿼리를 위한 Skill을 만들고 싶어.
      우리 테이블 구조와 비즈니스 로직을 설명할게."

Claude: "좋습니다! 몇 가지 질문을 드릴게요.
         1. 주로 어떤 테이블을 사용하시나요?
         2. 매출은 어떻게 계산하나요?
         3. 항상 적용해야 하는 필터가 있나요?"

You: "주요 테이블은 3개야:
      - monthly_revenue: 월별 매출
      - customers: 고객 정보
      - arr_metrics: ARR 지표

      매출 계산 시 항상 테스트 계정은 제외해야 해.
      WHERE account != 'Test'를 빼먹으면 수치가 왜곡돼."

Claude: "이해했습니다. 이 정보로 SKILL.md 초안을 작성해드릴게요..."</code></div>

    <h3>3단계: SKILL.md 작성 (Claude가 생성)</h3>
    <div class="code-block"><code>---
name: company-db-analysis
description: Use when analyzing company business data including revenue, ARR, customer metrics, or growth KPIs. Knows our table schemas, metric definitions, and required filters.
---

# Company Database Analysis Skill

## Core Tables

### monthly_revenue
- Columns: month, account, revenue, region
- Always filter: `WHERE account != 'Test'`

### customers
- Columns: customer_id, name, signup_date, plan
- Join key: customer_id

### arr_metrics
- Columns: date, arr, mrr, churn_rate
- Updated: Daily

## Standard Queries

### Monthly Revenue
\`\`\`sql
SELECT
  month,
  SUM(revenue) as total_revenue
FROM monthly_revenue
WHERE account != 'Test'
  AND month >= DATE_TRUNC('year', CURRENT_DATE)
GROUP BY month
ORDER BY month;
\`\`\`

### New Customers This Month
\`\`\`sql
SELECT COUNT(*) as new_customers
FROM customers
WHERE DATE_TRUNC('month', signup_date) = DATE_TRUNC('month', CURRENT_DATE);
\`\`\`

## Metric Definitions

- **ARR**: Annual Recurring Revenue (MRR * 12)
- **MRR**: Monthly Recurring Revenue
- **Churn Rate**: Customers lost / Total customers</code></div>

    <h3>4단계: References 폴더에 상세 스키마 추가</h3>
    <p>나중에 더 많은 테이블이 추가되면 references/full-schema.md에 저장</p>

    <h3>5단계: 테스트</h3>
    <div class="code-block"><code># 테스트 1: 정상 작동
You: "지난달 매출 알려줘"
Claude: [company-db-analysis skill 로드]
        "지난달 매출을 조회하겠습니다..."
        [SQL 쿼리 실행, 결과 반환]
        ✅ PASS

# 테스트 2: 필터 적용 확인
You: "전체 매출 합계를 알려줘"
Claude: [쿼리에 WHERE account != 'Test' 자동 포함]
        ✅ PASS

# 테스트 3: Out-of-scope
You: "Python으로 머신러닝 모델 만들어줘"
Claude: [company-db-analysis skill 로드 안 함]
        [일반 능력으로 답변]
        ✅ PASS</code></div>

    <h3>결과</h3>
    <p><strong>Before:</strong> CEO 질문 받으면 → SQL 작성 → 실행 → 결과 정리 → 답변 (20분 소요)</p>
    <p><strong>After:</strong> "지난달 매출 알려줘" → Claude가 자동 처리 (1분 소요)</p>
    <p><strong>시간 절약:</strong> 주 5회 × 19분 = 주당 95분 절약 = <strong>연간 82시간 절약</strong></p>
</div>
```

---

## 2. CLAUDE.md 섹션 개선 (Section 04)

### 2.1 실제 프로젝트 CLAUDE.md 예시 추가

**현재:** 개념적 설명만 존재

**개선:** 다양한 프로젝트 유형별 CLAUDE.md 예시 추가

#### 예시 1: Next.js 프로젝트

```markdown
# 프로젝트 컨텍스트

이것은 **SaaS 대시보드 웹 애플리케이션**입니다.

## 기술 스택

- **Frontend:** Next.js 14 (App Router), React 18, TypeScript
- **Styling:** Tailwind CSS, shadcn/ui components
- **State:** Zustand
- **Backend:** Next.js API Routes, Prisma ORM
- **Database:** PostgreSQL (Supabase)
- **Authentication:** NextAuth.js

## 프로젝트 구조

```
src/
├── app/              # Next.js App Router pages
│   ├── (auth)/      # 인증 관련 페이지
│   ├── (dashboard)/ # 로그인 후 페이지
│   └── api/         # API routes
├── components/       # React components
│   ├── ui/          # shadcn/ui components
│   └── features/    # 기능별 컴포넌트
├── lib/             # 유틸리티, DB 설정
└── types/           # TypeScript 타입
```

## 코딩 규칙

### TypeScript
- 모든 파일은 `.tsx` 또는 `.ts`
- `any` 타입 절대 사용 금지
- Props는 interface로 정의
- Zod로 런타임 validation

### React Components
- Server Components 우선 사용
- 'use client' 최소화
- 컴포넌트는 기능별로 분리

### API Routes
```typescript
// ✅ 올바른 패턴
export async function POST(req: Request) {
  const session = await getServerSession();
  if (!session) return new Response('Unauthorized', { status: 401 });

  const body = await req.json();
  const validated = schema.parse(body); // Zod validation

  // ... logic
}
```

### Database
- Prisma schema는 `prisma/schema.prisma`
- 모든 DB 접근은 `lib/db.ts`를 통해서만
- Migration: `npx prisma migrate dev`

## 자주 쓰는 명령어

```bash
npm run dev          # 개발 서버 (localhost:3000)
npm run build        # 프로덕션 빌드
npm run lint         # ESLint
npx prisma studio    # DB GUI
```

## 중요한 규칙

1. **절대 API 키를 코드에 하드코딩하지 말 것**
   - 모든 시크릿은 `.env.local`
   - `NEXT_PUBLIC_` prefix는 클라이언트에 노출됨을 의미

2. **데이터베이스 쿼리는 항상 try-catch로 감싸기**

3. **이미지는 Next.js Image 컴포넌트 사용**

4. **Loading states와 Error boundaries 필수**
```

**추가할 설명:**
```html
<div class="tip-box">
    <strong>💡 왜 이 정보가 중요한가?</strong>
    <p>Claude Code가 위 CLAUDE.md를 읽으면:</p>
    <ul>
        <li>✅ 새 API 만들 때 자동으로 Zod validation 추가</li>
        <li>✅ 컴포넌트 만들 때 Server Component 우선 사용</li>
        <li>✅ DB 쿼리 시 lib/db.ts를 통해서만 접근</li>
        <li>✅ 절대 API 키를 코드에 하드코딩하지 않음</li>
    </ul>
    <p><strong>결과:</strong> 매번 코딩 규칙을 설명하지 않아도 Claude가 알아서 따릅니다.</p>
</div>
```

#### 예시 2: Python 데이터 분석 프로젝트

```markdown
# Data Science Project - Customer Churn Analysis

## 목적
고객 이탈(Churn) 예측 모델 개발 및 분석

## 환경 설정

- Python 3.11
- 가상환경: `venv/`
- 의존성: `requirements.txt`

## 데이터

### 원본 데이터
- 위치: `data/raw/customers.csv`
- 크기: 100,000 rows
- 중요: **절대 원본 데이터를 수정하지 말 것**

### 처리된 데이터
- 위치: `data/processed/`
- 모든 전처리 결과는 여기에 저장

## 코딩 스타일

### Notebooks
- EDA: `notebooks/01_eda.ipynb`
- Modeling: `notebooks/02_modeling.ipynb`
- 각 노트북 상단에 목적과 결론 Markdown cell 추가

### Scripts
```python
# ✅ 올바른 패턴
import pandas as pd
from src.data.preprocessing import clean_data
from src.models.train import train_model

def main():
    """Main pipeline"""
    df = pd.read_csv('data/raw/customers.csv')
    df_clean = clean_data(df)
    model = train_model(df_clean)

if __name__ == '__main__':
    main()
```

### 데이터 처리 규칙
1. Pandas DataFrame은 변수명 `df`로 통일
2. 결측치 처리 전 항상 `df.info()` 출력
3. 스케일링은 StandardScaler 사용
4. 랜덤 시드: 42

### 시각화
- Matplotlib + Seaborn
- 색상 팔레트: 'viridis'
- 폰트 크기: 12pt
- 모든 그래프는 `reports/figures/`에 저장

## 모델링 규칙

- Train/Test split: 80/20
- Cross-validation: 5-fold
- Metric: ROC-AUC (class imbalance 고려)
- Baseline: Logistic Regression
- 모든 실험 결과는 `experiments.log`에 기록

## Git 규칙

- 절대 커밋하지 말 것: `.csv`, `.pkl`, `__pycache__/`
- 노트북 커밋 전 Restart & Run All 실행
```

---

### 2.2 CLAUDE.md vs Skills 비교 표 개선

**현재 표:**
```
| 구분 | CLAUDE.md | Skills |
|------|-----------|--------|
| 목적 | 프로젝트 이해 | 재사용 가능한 작업 자동화 |
```

**개선된 표 (실전 예시 포함):**

```html
<table class="comparison-table">
    <tr>
        <th>구분</th>
        <th>CLAUDE.md</th>
        <th>Skills</th>
    </tr>
    <tr>
        <td><strong>목적</strong></td>
        <td>이 프로젝트 이해</td>
        <td>여러 프로젝트에서 재사용 가능한 지식</td>
    </tr>
    <tr>
        <td><strong>위치</strong></td>
        <td>프로젝트 루트 (`/CLAUDE.md`)</td>
        <td>공유 Skills 디렉토리 (`~/.claude/skills/`)</td>
    </tr>
    <tr>
        <td><strong>범위</strong></td>
        <td>한 프로젝트</td>
        <td>모든 프로젝트</td>
    </tr>
    <tr>
        <td><strong>Context 로딩</strong></td>
        <td>항상 로드됨 (세션 시작 시)</td>
        <td>필요할 때만 로드 (progressive disclosure)</td>
    </tr>
    <tr>
        <td><strong>예시 1</strong></td>
        <td>"이 프로젝트는 Next.js 14 App Router를 사용합니다"</td>
        <td>"모든 프론트엔드에서 Inter 폰트를 피하세요"</td>
    </tr>
    <tr>
        <td><strong>예시 2</strong></td>
        <td>"API 키는 절대 하드코딩하지 마세요"</td>
        <td>"회사 DB 쿼리 시 항상 테스트 계정 제외"</td>
    </tr>
    <tr>
        <td><strong>예시 3</strong></td>
        <td>"컴포넌트는 src/components/features/에 저장"</td>
        <td>"마크다운을 HTML로 변환하는 방법"</td>
    </tr>
    <tr>
        <td><strong>크기 권장</strong></td>
        <td>200-500 단어 (항상 로드되므로 간결하게)</td>
        <td>무제한 (필요한 부분만 로드)</td>
    </tr>
    <tr>
        <td><strong>업데이트 빈도</strong></td>
        <td>프로젝트 진행 중 수시로</td>
        <td>안정화된 후 가끔</td>
    </tr>
    <tr>
        <td><strong>공유 방법</strong></td>
        <td>Git으로 프로젝트와 함께</td>
        <td>Plugin, 내부 저장소, 또는 Skill 마켓</td>
    </tr>
</table>
```

---

## 3. Hooks 섹션 개선 (Section 05)

### 3.1 실전 Hook 예시 추가

**현재:** 8가지 Hook 유형 나열만

**개선:** 각 Hook의 실제 사용 시나리오와 코드 예시 추가

#### 예시: Tool Call Hook으로 자동 테스트 실행

```html
<div class="section">
    <h2>💼 실전 Hooks 예시</h2>

    <h3>시나리오 1: 코드 수정 시 자동으로 테스트 실행</h3>

    <div class="description">
        <strong>문제:</strong> Claude Code가 코드를 수정할 때마다 테스트가 통과하는지 수동으로 확인해야 함
        <br><strong>해결:</strong> Tool Call Hook으로 Edit 도구 사용 시 자동으로 테스트 실행
    </div>

    <h4>Claude Code 설정 파일 (config.json)</h4>
    <div class="code-block"><code>{
  "hooks": {
    "tool_call": {
      "Edit": "npm test -- --related {file_path} --passWithNoTests"
    }
  }
}</code></div>

    <h4>작동 방식</h4>
    <ol>
        <li>Claude Code가 <code>src/utils/math.ts</code> 수정</li>
        <li>Edit 도구 호출 감지</li>
        <li>자동으로 <code>npm test -- --related src/utils/math.ts</code> 실행</li>
        <li>테스트 통과 여부를 Claude에게 피드백</li>
        <li>실패 시 Claude가 자동으로 수정</li>
    </ol>

    <div class="tip-box">
        <strong>💡 생산성 향상</strong>
        이 Hook 하나로 "코드 수정 → 테스트 실행 → 결과 확인 → 피드백"
        사이클이 완전 자동화됩니다.
    </div>
</div>
```

#### 예시: User Prompt Submit Hook으로 자동 Lint

```html
<div class="section">
    <h3>시나리오 2: 작업 시작 전 자동 Lint 검사</h3>

    <div class="description">
        <strong>문제:</strong> Claude가 이미 린트 오류가 있는 코드베이스에서 작업하면 혼란스러워함
        <br><strong>해결:</strong> 모든 요청 전에 자동으로 lint 실행 및 결과 제공
    </div>

    <h4>설정</h4>
    <div class="code-block"><code>{
  "hooks": {
    "user_prompt_submit": "npm run lint -- --format json > lint-results.json && cat lint-results.json"
  }
}</code></div>

    <h4>실행 예시</h4>
    <div class="code-block"><code>User: "로그인 페이지에 로딩 스피너 추가해줘"

[Hook 자동 실행: npm run lint]

Lint Results:
  src/components/LoginForm.tsx
    12:5  error  'useState' is not defined  no-undef
    24:10 warning  Missing return type  @typescript-eslint/explicit-module-boundary-types

Claude: "먼저 기존 lint 오류를 수정하겠습니다.
         1. useState import 추가
         2. 반환 타입 명시
         그 다음 로딩 스피너를 추가하겠습니다."

[Claude가 lint 오류까지 함께 수정]</code></div>

    <div class="tip-box">
        <strong>⚠️ 주의사항</strong>
        Lint가 너무 느리면 모든 요청이 지연됩니다.
        빠른 프로젝트에만 사용하거나, 특정 폴더만 검사하도록 설정하세요.
    </div>
</div>
```

#### 예시: Git Commit Hook으로 커밋 메시지 자동 개선

```html
<div class="section">
    <h3>시나리오 3: 커밋 메시지 자동 개선 및 규칙 준수</h3>

    <div class="description">
        <strong>문제:</strong> 팀의 커밋 메시지 컨벤션이 있지만 Claude가 모름
        <br><strong>해결:</strong> Git 명령어 실행 전에 규칙을 주입
    </div>

    <h4>설정</h4>
    <div class="code-block"><code>{
  "hooks": {
    "tool_call": {
      "Bash": {
        "when": "command includes 'git commit'",
        "run": "cat .github/commit-conventions.md"
      }
    }
  }
}</code></div>

    <h4>commit-conventions.md</h4>
    <div class="code-block"><code># Commit Message Conventions

Format: `<type>(<scope>): <subject>`

Types:
- feat: 새 기능
- fix: 버그 수정
- docs: 문서만 변경
- style: 코드 의미 영향 없는 변경 (포매팅)
- refactor: 리팩토링
- test: 테스트 추가/수정
- chore: 빌드 프로세스나 도구 변경

Examples:
✅ feat(auth): add Google OAuth login
✅ fix(api): handle null user in /profile endpoint
❌ update stuff
❌ fixed bug</code></div>

    <h4>작동 예시</h4>
    <div class="code-block"><code>Claude: "변경사항을 커밋하겠습니다"
[Hook이 commit-conventions.md 주입]

Claude가 작성한 커밋 메시지:
"feat(dashboard): add real-time revenue chart with WebSocket updates

- Implemented Chart.js integration
- Added WebSocket connection handler
- Updated dashboard layout for new chart widget"

✅ 컨벤션 완벽 준수!</code></div>
</div>
```

---

## 4. 실전 워크플로우 섹션 개선 (Section 07)

### 4.1 업무 시나리오별 상세 워크플로우 추가

**현재:** 일반적인 워크플로우 설명만

**개선:** 실제 업무 상황별 단계별 가이드 추가

#### 워크플로우 1: 레거시 코드 리팩토링

```html
<div class="section">
    <h2>📋 실전 워크플로우: 레거시 코드 리팩토링</h2>

    <h3>상황</h3>
    <p>2년 전 작성된 3,000줄짜리 React 컴포넌트를 현대적인 구조로 리팩토링해야 합니다.</p>

    <h3>전통적인 방법 (3-5일 소요)</h3>
    <ol>
        <li>코드 전체 읽으면서 이해 (4-6시간)</li>
        <li>의존성 파악 (2-3시간)</li>
        <li>테스트 코드 작성 (4-6시간)</li>
        <li>점진적 리팩토링 (16-24시간)</li>
        <li>회귀 테스트 (4-6시간)</li>
    </ol>

    <h3>Claude Code와 함께 (4-6시간 소요)</h3>

    <h4>1단계: 컨텍스트 제공 (5분)</h4>
    <div class="code-block"><code>claude

You: "src/components/UserDashboard.tsx를 리팩토링하고 싶어.
      이 파일은 3000줄이고, 여러 기능이 섞여 있어.
      목표는:
      1. 기능별로 작은 컴포넌트로 분리
      2. Custom hooks로 로직 추출
      3. TypeScript 타입 개선
      4. 테스트 추가

      먼저 파일을 분석하고 리팩토링 계획을 세워줘."</code></div>

    <h4>2단계: Claude의 분석 (자동, 2-3분)</h4>
    <div class="code-block"><code>Claude: "파일을 분석했습니다. 다음과 같이 구성되어 있네요:

📊 구조 분석:
- State: 25개 useState (너무 많음)
- API calls: 8개 엔드포인트 직접 fetch
- 이벤트 핸들러: 15개
- 렌더링 로직: 500줄

🎯 리팩토링 계획:

1단계: Custom Hooks 추출
  - useUserData.ts (API 호출)
  - useUserStats.ts (통계 계산)
  - useNotifications.ts (알림 관리)

2단계: 컴포넌트 분리
  - UserProfile.tsx (프로필 섹션)
  - UserStats.tsx (통계 대시보드)
  - UserActivity.tsx (활동 내역)
  - UserSettings.tsx (설정)

3단계: 타입 정의
  - types/user.ts

4단계: 테스트
  - __tests__/UserDashboard.test.tsx

진행할까요?"</code></div>

    <h4>3단계: 승인 및 실행 (1분)</h4>
    <div class="code-block"><code>You: "좋아, 진행해줘"

Claude: [자동으로 진행]
  ✅ Created: hooks/useUserData.ts
  ✅ Created: hooks/useUserStats.ts
  ✅ Created: hooks/useNotifications.ts
  ✅ Created: components/UserProfile.tsx
  ✅ Created: components/UserStats.tsx
  ✅ Created: components/UserActivity.tsx
  ✅ Created: components/UserSettings.tsx
  ✅ Created: types/user.ts
  ✅ Updated: UserDashboard.tsx (3000줄 → 150줄)
  ✅ Created: __tests__/UserDashboard.test.tsx</code></div>

    <h4>4단계: 테스트 및 검증 (30분)</h4>
    <div class="code-block"><code>You: "테스트 실행해줘"

Claude: [Hook이 자동으로 테스트 실행]
  Running tests...
  ❌ FAIL: UserStats.test.tsx
    Expected 3 API calls, received 2

Claude: "테스트 실패를 발견했습니다. useUserStats에서
         fetchRecentActivity 호출이 누락되었네요. 수정하겠습니다."

  ✅ Fixed: hooks/useUserStats.ts
  ✅ PASS: All tests (24/24)</code></div>

    <h4>5단계: 코드 리뷰 및 마무리 (2-3시간)</h4>
    <div class="code-block"><code>You: "코드 리뷰 해줘"

Claude: "리팩토링 결과를 분석했습니다:

📈 개선 사항:
  - 줄 수: 3,000 → 1,200 (60% 감소)
  - 컴포넌트 복잡도: High → Low
  - 테스트 커버리지: 0% → 85%
  - TypeScript 타입 안정성: 개선
  - 재사용 가능한 hooks: 3개 추출

⚠️ 추가 개선 가능:
  1. useUserData에 React Query 적용하면 캐싱 가능
  2. UserStats에 메모이제이션 추가 권장
  3. Error Boundary 추가 고려

이대로 PR 생성할까요?"

You: "React Query는 나중에 하고, 일단 PR 만들어줘"

Claude: [자동으로 PR 생성]
  ✅ Created PR: "refactor(dashboard): break down UserDashboard into modular components"
  📝 Description includes: before/after comparison, test coverage, breaking changes
  🔗 https://github.com/yourrepo/pull/423</code></div>

    <div class="tip-box">
        <strong>📊 결과 비교</strong>
        <ul>
            <li><strong>시간:</strong> 3-5일 → 4-6시간 (85% 단축)</li>
            <li><strong>품질:</strong> 수동 리팩토링과 동등 이상</li>
            <li><strong>테스트:</strong> 0% → 85% 커버리지</li>
            <li><strong>문서화:</strong> PR 설명 자동 생성</li>
        </ul>
    </div>
</div>
```

#### 워크플로우 2: 프로덕션 버그 긴급 수정

```html
<div class="section">
    <h2>🚨 실전 워크플로우: 프로덕션 버그 긴급 수정</h2>

    <h3>상황</h3>
    <p>금요일 저녁 6시. 고객들이 결제를 할 수 없다는 제보가 쏟아집니다.
    에러 로그에는 "Stripe API timeout" 메시지만 보입니다.</p>

    <h3>전통적인 방법 (2-4시간 + 스트레스)</h3>
    <ol>
        <li>에러 로그 확인 (10분)</li>
        <li>관련 코드 찾기 (30분)</li>
        <li>로컬에서 재현 시도 (30-60분)</li>
        <li>원인 파악 (30-60분)</li>
        <li>수정 및 테스트 (30분)</li>
        <li>배포 (10-20분)</li>
    </ol>

    <h3>Claude Code와 함께 (20-40분)</h3>

    <h4>1단계: 즉시 컨텍스트 제공 (30초)</h4>
    <div class="code-block"><code>claude

You: "URGENT: 프로덕션에서 결제가 안 됨.
      에러: Stripe API timeout
      로그: logs/error-2024-01-15.log
      빨리 원인 찾고 수정해줘"</code></div>

    <h4>2단계: Claude의 즉시 분석 (2-3분)</h4>
    <div class="code-block"><code>Claude: [에러 로그 분석]
  "logs/error-2024-01-15.log를 분석했습니다.

  🔍 발견한 패턴:
  - 18:02부터 Stripe API timeout 발생
  - 모두 POST /api/checkout에서 발생
  - 타임아웃: 30초 (Stripe 기본 timeout)

  💡 관련 코드:
  - src/pages/api/checkout.ts (결제 API)
  - lib/stripe/createPaymentIntent.ts (Stripe 호출)

  📊 최근 변경사항 확인:
  - git log 확인 결과, 어제 오후 5시에
    'feat: add detailed invoice generation' 커밋
  - 이 커밋에서 createPaymentIntent에 invoice 생성 로직 추가

  🎯 의심되는 원인:
  createPaymentIntent 함수가 이제 두 가지 작업을 함:
  1. Stripe Payment Intent 생성 (빠름)
  2. PDF invoice 생성 (느림, 20-30초)

  이 두 작업이 순차적으로 실행되어 30초 타임아웃 발생"</code></div>

    <h4>3단계: 수정안 제시 (1분)</h4>
    <div class="code-block"><code>Claude: "빠른 수정 방법 2가지를 제안합니다:

  옵션 1: 즉시 배포 가능 (5분)
    - Invoice 생성을 async background job으로 이동
    - 결제 성공 후 나중에 invoice 생성
    - 장점: 즉시 해결, 안전
    - 단점: invoice 생성이 약간 지연됨

  옵션 2: 완전한 해결 (20분)
    - Invoice 생성을 별도 API로 분리
    - Queue 시스템 (BullMQ) 도입
    - 장점: 더 나은 아키텍처
    - 단점: 테스트 시간 필요

  긴급 상황이므로 옵션 1을 권장합니다.
  진행할까요?"</code></div>

    <h4>4단계: 승인 및 즉시 수정 (3-5분)</h4>
    <div class="code-block"><code>You: "옵션 1로 즉시 수정해줘"

Claude: [자동 수정 진행]
  ✅ Updated: lib/stripe/createPaymentIntent.ts

  변경 내용:
  Before:
  ```typescript
  async function createPaymentIntent(amount, customerId) {
    const intent = await stripe.paymentIntents.create({...});
    await generateInvoicePDF(intent.id); // 20-30초 소요
    return intent;
  }
  ```

  After:
  ```typescript
  async function createPaymentIntent(amount, customerId) {
    const intent = await stripe.paymentIntents.create({...});

    // Background job으로 이동
    await queue.add('generate-invoice', {
      paymentIntentId: intent.id
    });

    return intent; // 즉시 반환
  }
  ```

  ✅ Created: jobs/generateInvoice.ts (background worker)
  ✅ Updated: tests/api/checkout.test.ts
  ✅ All tests pass (12/12)</code></div>

    <h4>5단계: 검증 및 배포 (5-10분)</h4>
    <div class="code-block"><code>You: "로컬에서 테스트하고 배포까지 해줘"

Claude: [테스트 진행]
  ✅ Local test: Payment completes in 2.3s (was 31.2s)
  ✅ Invoice generation queued successfully
  ✅ Invoice generated 5 seconds later

[Git 작업]
  ✅ git add .
  ✅ git commit -m "fix(checkout): move invoice generation to background job"
  ✅ git push origin hotfix/checkout-timeout

[배포 진행]
  ✅ Created PR: #425
  ✅ CI/CD tests: PASS
  ✅ Deploying to production...
  ✅ Deployed in 3min 45sec

🎉 수정 완료!
  - 배포 시간: 18:23
  - 총 소요: 23분
  - 결제 시간: 31초 → 2.3초</code></div>

    <h4>6단계: 사후 분석 (5분)</h4>
    <div class="code-block"><code>Claude: "버그 리포트를 작성했습니다:

  ## Post-Mortem: Checkout Timeout (2024-01-15)

  ### Timeline
  - 18:02: 첫 에러 발생
  - 18:05: 제보 접수
  - 18:06: Claude Code로 분석 시작
  - 18:10: 원인 파악
  - 18:15: 수정 완료
  - 18:23: 배포 완료
  - **총 소요 시간: 23분**

  ### Root Cause
  어제 추가한 invoice 생성 기능이 동기적으로 실행되어
  결제 API가 30초 타임아웃 초과

  ### Fix
  Invoice 생성을 background job으로 이동

  ### Prevention
  1. 모든 API는 5초 이내 응답 목표
  2. 무거운 작업은 항상 background job
  3. API 성능 모니터링 추가 (TODO)

  저장 위치: docs/postmortems/2024-01-15-checkout-timeout.md"</code></div>

    <div class="tip-box">
        <strong>⏱️ 결과 비교</strong>
        <ul>
            <li><strong>시간:</strong> 2-4시간 → 23분 (88% 단축)</li>
            <li><strong>스트레스:</strong> 극심함 → 최소화</li>
            <li><strong>문서화:</strong> 자동 생성 (post-mortem)</li>
            <li><strong>주말 망침:</strong> 예방 성공! 😎</li>
        </ul>
    </div>
</div>
```

---

## 5. 조직 전체 도입 섹션 개선 (Section 08)

### 5.1 단계별 도입 로드맵 추가

**현재:** 추상적인 전략만 설명

**개선:** 실제 회사 규모별 구체적 도입 계획 추가

```html
<div class="section">
    <h2>🏢 회사 규모별 도입 전략</h2>

    <h3>소규모 스타트업 (10명 이하)</h3>

    <h4>1주차: Pilot</h4>
    <ul>
        <li><strong>Day 1:</strong> CTO/Tech Lead가 개인 프로젝트에서 시도</li>
        <li><strong>Day 2-3:</strong> 팀 회의에서 데모</li>
        <li><strong>Day 4-5:</strong> 2-3명이 실제 업무에 사용</li>
        <li><strong>체크포인트:</strong> 생산성 20% 이상 향상 시 전체 도입</li>
    </ul>

    <h4>2주차: 전체 도입</h4>
    <ul>
        <li>모든 개발자에게 계정 제공</li>
        <li>팀 CLAUDE.md 작성 (2시간)</li>
        <li>첫 번째 공유 Skill 만들기</li>
    </ul>

    <h4>1개월차: 최적화</h4>
    <ul>
        <li>Hooks 설정 (자동 테스트, lint)</li>
        <li>팀 Skill library 구축</li>
        <li>Best practices 문서화</li>
    </ul>

    <div class="cost-box">
        <strong>💰 투자 대비 효과</strong>
        <ul>
            <li>비용: $20/월 × 10명 = $200/월</li>
            <li>시간 절약: 10시간/월 × 10명 = 100시간/월</li>
            <li>시간당 급여 $50 가정: $5,000/월 절약</li>
            <li><strong>ROI: 2,500%</strong></li>
        </ul>
    </div>

    <hr>

    <h3>중견 기업 (50-200명)</h3>

    <h4>1개월차: Pilot Program</h4>
    <ul>
        <li><strong>Week 1:</strong> 5명의 early adopters 선정</li>
        <li><strong>Week 2-3:</strong> 실제 프로젝트에서 사용</li>
        <li><strong>Week 4:</strong> 결과 측정 및 리포트</li>
    </ul>

    <div class="metrics-box">
        <strong>📊 측정 지표</strong>
        <ul>
            <li>PR 생성 속도 (Before/After)</li>
            <li>코드 리뷰 시간 (Before/After)</li>
            <li>버그 수정 시간 (Before/After)</li>
            <li>개발자 만족도 설문</li>
        </ul>
    </div>

    <h4>2-3개월차: 단계적 확대</h4>
    <ul>
        <li>한 팀씩 순차 도입 (주당 1팀)</li>
        <li>각 팀별 CLAUDE.md 작성 지원</li>
        <li>Skills 중앙 저장소 구축</li>
    </ul>

    <h4>4-6개월차: 조직 표준화</h4>
    <ul>
        <li>회사 공식 Skill library 구축</li>
        <li>Best practices 가이드 작성</li>
        <li>정기적인 sharing session</li>
    </ul>

    <hr>

    <h3>대기업 (500명 이상)</h3>

    <h4>Q1: 파일럿 및 평가</h4>
    <ul>
        <li>3개 팀 선정 (각 다른 도메인)</li>
        <li>보안 감사 및 승인</li>
        <li>ROI 정량화</li>
    </ul>

    <h4>Q2: 부서별 확대</h4>
    <ul>
        <li>성공적인 팀의 사례 공유</li>
        <li>내부 Skills 마켓플레이스 구축</li>
        <li>중앙 DevOps 팀이 Hooks 템플릿 제공</li>
    </ul>

    <h4>Q3-Q4: 전사 표준</h4>
    <ul>
        <li>신입 온보딩에 Claude Code 포함</li>
        <li>회사 코딩 스탠다드를 Skill로 코드화</li>
        <li>지속적인 개선 및 업데이트</li>
    </ul>

    <div class="enterprise-box">
        <strong>🏢 엔터프라이즈 고려사항</strong>
        <ul>
            <li><strong>보안:</strong> Self-hosted 옵션, SOC 2 인증 확인</li>
            <li><strong>거버넌스:</strong> Skills 승인 프로세스</li>
            <li><strong>규정 준수:</strong> 코드 감사 로그</li>
            <li><strong>통합:</strong> 기존 CI/CD, Jira, Slack 연동</li>
        </ul>
    </div>
</div>
```

---

## 6. 성능 최적화 섹션 개선 (Section 09)

### 6.1 Context Window 최적화 실전 예시

**개선:** Before/After 비교로 구체적 개선 방법 제시

```html
<div class="section">
    <h2>⚡ Context Window 최적화 실전</h2>

    <h3>문제 상황</h3>
    <p>대규모 모노레포 프로젝트에서 Claude Code가 느려지고 있습니다.
    Context window가 부족해서 파일을 제대로 읽지 못합니다.</p>

    <h3>❌ Before: 최적화 전 CLAUDE.md (1,500 단어)</h3>
    <div class="code-block"><code># 프로젝트 컨텍스트

이 프로젝트는 대규모 e커머스 플랫폼입니다.

## 기술 스택
- Frontend: React 18, Next.js 14, TypeScript 5.2, Tailwind CSS...
- Backend: Node.js 20, Express 4.18, PostgreSQL 15...
- Infrastructure: AWS EC2, S3, CloudFront, Lambda...
(... 500줄 계속)

## API 엔드포인트 목록
### User APIs
- GET /api/users - 사용자 목록 조회
  - Query params: page, limit, search, sort
  - Response: { users: User[], total: number, page: number }
  - Authentication: Required
  - Rate limit: 100/min
- POST /api/users - 사용자 생성
  - Body: { email, password, name, phone }
  - Response: { user: User, token: string }
  - Validation: email must be unique...
(... 200개 엔드포인트 × 10줄 = 2,000줄)

## 데이터베이스 스키마
### users 테이블
- id: UUID, primary key
- email: VARCHAR(255), unique, not null
- password_hash: VARCHAR(255), not null
- created_at: TIMESTAMP, default now()
(... 50개 테이블 상세 스키마)

## 코딩 규칙
(... 300줄)</code></div>

    <div class="problem-box">
        <strong>⚠️ 문제점</strong>
        <ul>
            <li>CLAUDE.md: 1,500 단어 (항상 로드)</li>
            <li>Context window의 25% 소비</li>
            <li>실제로 필요한 정보는 10%뿐</li>
            <li>Claude가 최신 코드를 읽을 공간 부족</li>
        </ul>
    </div>

    <h3>✅ After: 최적화 후 구조</h3>

    <h4>CLAUDE.md (200 단어)</h4>
    <div class="code-block"><code># 프로젝트 컨텍스트

대규모 e커머스 플랫폼 (React + Node.js + PostgreSQL)

## 핵심 규칙

1. **TypeScript 필수**: any 금지, 모든 함수에 타입
2. **API 응답 형식**: `{ data, error, timestamp }` 통일
3. **에러 처리**: try-catch 필수
4. **테스트**: 신규 기능은 테스트 포함

## 코딩 스타일

- React: Functional components, hooks
- 파일명: kebab-case
- 컴포넌트: PascalCase
- 함수: camelCase

## 상세 정보

- API docs: `docs/api/README.md`
- DB schema: `docs/database/schema.md`
- 아키텍처: `docs/architecture/overview.md`</code></div>

    <h4>Skill: API Documentation (Progressive Disclosure)</h4>
    <div class="code-block"><code>---
name: api-docs
description: Use when working with API endpoints, need to know API structure, request/response formats, or authentication requirements
---

# API Documentation Skill

## Quick Reference

For detailed endpoint documentation, see:
- User APIs → `references/users.md`
- Product APIs → `references/products.md`
- Order APIs → `references/orders.md`
- Payment APIs → `references/payments.md`

## Standard Patterns

All APIs follow:
- Response: `{ data, error, timestamp }`
- Auth: Bearer token in header
- Error codes: 400 (validation), 401 (auth), 404 (not found), 500 (server)

---

references/users.md (Claude가 필요할 때만 로드):
... 200개 엔드포인트 상세 문서 ...

references/products.md:
... 상품 관련 API 문서 ...
</code></div>

    <div class="success-box">
        <strong>✅ 개선 결과</strong>
        <ul>
            <li>CLAUDE.md: 1,500 단어 → 200 단어 (87% 감소)</li>
            <li>Context 사용: 25% → 3%</li>
            <li>API 작업 시만 API Skill 로드 (필요시 추가 10%)</li>
            <li>코드 읽기 공간: 75% → 87% (16% 증가)</li>
            <li><strong>체감 속도: 2-3배 향상</strong></li>
        </ul>
    </div>
</div>
```

---

## 7. FAQ 섹션 개선 (Section 10)

### 7.1 실제 사용자 질문 기반 Q&A 추가

```html
<h3>Q: Claude Code가 내 코드 스타일을 학습하나요?</h3>
<div class="answer-box">
    <p><strong>A:</strong> 아니요, 각 세션은 독립적입니다. 하지만 CLAUDE.md와 Skills로 "학습한 것처럼" 동작하게 만들 수 있습니다.</p>

    <strong>예시:</strong>
    <div class="code-block"><code># CLAUDE.md

## 내 코딩 스타일

**React 컴포넌트 구조:**
```typescript
// ✅ 항상 이 순서로:
import React from 'react';
import { externalLibs } from 'external';
import { internalUtils } from '@/utils';
import { types } from './types';

export function MyComponent({ prop1, prop2 }: Props) {
  // 1. Hooks
  const [state, setState] = useState();

  // 2. Handlers
  const handleClick = () => {};

  // 3. Effects
  useEffect(() => {}, []);

  // 4. Render
  return <div>...</div>;
}
```

이제 Claude Code는 항상 이 패턴으로 컴포넌트를 생성합니다.</code></div>
</div>

<h3>Q: 여러 프로젝트를 동시에 작업할 때 어떻게 하나요?</h3>
<div class="answer-box">
    <p><strong>A:</strong> 각 프로젝트별로 별도 세션을 띄우거나, 프로젝트 전환 시 컨텍스트를 명시하세요.</p>

    <strong>방법 1: 별도 터미널</strong>
    <div class="code-block"><code># Terminal 1 - Frontend
cd ~/projects/frontend
claude

# Terminal 2 - Backend
cd ~/projects/backend
claude</code></div>

    <strong>방법 2: 프로젝트 전환</strong>
    <div class="code-block"><code>You: "이제 backend 프로젝트로 전환할게.
      위치: ~/projects/backend
      CLAUDE.md를 다시 읽어줘."

Claude: [backend/CLAUDE.md 로드]
        "Backend 프로젝트로 전환했습니다.
         Node.js + Express + PostgreSQL 프로젝트네요."</code></div>
</div>

<h3>Q: Claude Code가 잘못된 코드를 생성하면 어떻게 하나요?</h3>
<div class="answer-box">
    <p><strong>A:</strong> 즉시 피드백을 주면 Claude가 수정합니다. Hooks로 자동 검증도 가능합니다.</p>

    <strong>즉시 피드백:</strong>
    <div class="code-block"><code>Claude: [코드 생성 완료]

You: "이 코드는 null 체크가 빠져있어.
      user가 undefined일 수 있어."

Claude: "맞습니다, 수정하겠습니다."
        [자동으로 null 체크 추가]</code></div>

    <strong>Hook으로 자동 검증:</strong>
    <div class="code-block"><code>{
  "hooks": {
    "tool_call": {
      "Edit": "npm run typecheck && npm run lint"
    }
  }
}</code></div>

    <p>이제 코드 수정 시 자동으로 타입 체크와 lint가 실행되어 오류를 즉시 발견합니다.</p>
</div>
```

---

## 8. 추가 제안: 인터랙티브 요소

### 8.1 Progress Tracker 추가

각 섹션 하단에 사용자 진행 상황을 체크할 수 있는 체크리스트 추가:

```html
<div class="progress-tracker">
    <h3>✅ 이 섹션에서 배운 것</h3>
    <label><input type="checkbox"> Skills의 기본 구조 이해</label>
    <label><input type="checkbox"> SKILL.md와 references 폴더 차이 이해</label>
    <label><input type="checkbox"> 실제 Skill 예시를 보고 구조 파악</label>
    <label><input type="checkbox"> 내 프로젝트에 적용할 Skill 아이디어 생각</label>
</div>
```

### 8.2 Try It Yourself 섹션

각 주요 개념 후에 바로 따라해볼 수 있는 실습 추가:

```html
<div class="try-it-box">
    <h3>🎯 지금 바로 해보기</h3>
    <ol>
        <li>터미널을 열고 <code>claude</code> 실행</li>
        <li>"간단한 로그인 API를 만들어줘" 요청</li>
        <li>생성된 코드 확인</li>
        <li>"이제 테스트 코드도 추가해줘" 요청</li>
    </ol>
    <p><strong>예상 소요 시간:</strong> 3분</p>
</div>
```

---

## 결론

이 제안 문서의 핵심 개선 포인트:

1. **구체성:** 추상적 개념 대신 실제 사용 가능한 예시
2. **단계별 가이드:** 따라하기 쉬운 워크플로우
3. **Before/After 비교:** 개선 효과를 명확히 보여줌
4. **실전 시나리오:** 실제 업무 상황 기반
5. **측정 가능한 결과:** ROI, 시간 절약 등 정량적 지표

이런 개선을 통해 HTML 가이드는 단순 참고 문서가 아닌 **실전 플레이북**으로 발전할 수 있습니다.
