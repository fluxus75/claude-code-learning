# HTML 가이드 최종 개선 계획

**작성일:** 2025년 1월
**목적:** correction-applied.md의 보류된 작업들을 Apple 브랜드 디자인으로 전환하고 완료

---

## 📋 작업 목록 (우선순위순)

### 1. 🎨 색상 스킴 개선 (Apple Brand Colors)

**현재 상태:**
- Purple gradient: `linear-gradient(135deg, #667eea 0%, #764ba2 100%)`
- 전형적인 AI/Tech 스타일

**변경 후:**
- **Apple Light/Dark 테마 기반**
- SF Pro 스타일 색상 시스템

#### Apple 브랜드 컬러 팔레트

```css
:root {
  /* Apple System Colors - Light Mode */
  --apple-blue: #007AFF;
  --apple-gray: #F5F5F7;
  --apple-dark: #1D1D1F;
  --apple-text: #1D1D1F;
  --apple-text-secondary: #86868B;

  /* Apple Gradients */
  --apple-gradient-primary: linear-gradient(135deg, #007AFF 0%, #00C7BE 100%);
  --apple-gradient-hero: linear-gradient(180deg, #F5F5F7 0%, #FFFFFF 100%);

  /* Apple Accent Colors */
  --apple-green: #34C759;
  --apple-red: #FF3B30;
  --apple-orange: #FF9500;
  --apple-yellow: #FFCC00;

  /* Shadows */
  --apple-shadow-sm: 0 2px 8px rgba(0, 0, 0, 0.04);
  --apple-shadow-md: 0 4px 16px rgba(0, 0, 0, 0.08);
  --apple-shadow-lg: 0 8px 32px rgba(0, 0, 0, 0.12);
}
```

#### 적용 범위
- ✅ 헤더 배경: purple gradient → Apple gradient
- ✅ 버튼 색상: #667eea → #007AFF
- ✅ Tip 박스: 파란색 계열 → Apple blue
- ✅ 코드 블록: 기존 dark 테마 유지 (Apple Developer 스타일)
- ✅ 전체 배경: white/gray 시스템

---

### 2. 🔤 폰트 선택 개선 (Distinctive Fonts)

**현재 상태:**
```css
font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
```

**변경 후 (Apple 스타일):**

```css
:root {
  /* Typography - Apple 스타일 */
  --font-display: -apple-system, BlinkMacSystemFont, "SF Pro Display",
                   "Helvetica Neue", Arial, sans-serif;
  --font-text: -apple-system, BlinkMacSystemFont, "SF Pro Text",
               "Helvetica Neue", Arial, sans-serif;
  --font-mono: "SF Mono", Monaco, "Cascadia Code", "Roboto Mono",
               "Courier New", monospace;
}

body {
  font-family: var(--font-text);
  font-size: 17px; /* Apple default */
  line-height: 1.47059; /* Apple ratio */
  letter-spacing: -0.022em;
}

h1, h2, h3 {
  font-family: var(--font-display);
  font-weight: 600; /* SF Pro 특유의 weight */
  letter-spacing: -0.005em;
}

.code-block code {
  font-family: var(--font-mono);
  font-size: 15px;
  line-height: 1.6;
}
```

**폰트 특징:**
- `-apple-system`: macOS/iOS 시스템 폰트
- `SF Pro Display`: 큰 제목용 (24px+)
- `SF Pro Text`: 본문용 (최적화된 가독성)
- `SF Mono`: 코드용 (Apple 공식 모노스페이스)

---

### 3. 📚 Frontend Design 독립 섹션 추가

**위치:** Section 11 (새로 생성)
**파일명:** `section-11-frontend-design.html`

#### 구조

```
Section 11: Frontend Design with Claude Code
├── 소개
│   └── 왜 AI 생성 디자인은 Generic한가?
├── Anti-Patterns (피해야 할 것)
│   ├── Generic Fonts (Inter, Roboto, Arial)
│   ├── Clichéd Colors (Purple gradients)
│   └── Predictable Layouts
├── Best Practices (권장 패턴)
│   ├── Typography
│   │   ├── 폰트 선택 가이드
│   │   └── 크기/Weight 대비
│   ├── Color & Theme
│   │   ├── Dominant + Accent 패턴
│   │   └── CSS Variables 활용
│   ├── Motion & Animation
│   │   ├── Page Load Animation
│   │   └── Micro-interactions
│   └── Backgrounds
│       ├── Layered Gradients
│       └── Mesh Gradients
├── 실전 예시
│   ├── Before/After (Generic vs Distinctive)
│   ├── Landing Page 예시
│   └── Dashboard 예시
└── Frontend Design Skill 활용
    ├── Skill 구조 설명
    └── 자동 적용 방법
```

#### 핵심 내용

1. **Anti-Patterns 상세 설명**
   - 왜 Inter/Roboto를 피해야 하는가
   - Purple gradient가 문제인 이유
   - Before/After 코드 비교

2. **실용적 가이드**
   - 폰트 선택 플로우차트
   - 색상 조합 예시
   - 애니메이션 코드 스니펫

3. **frontend-design Skill 통합**
   - Skill 자동 활성화 조건
   - Progressive Disclosure 구조
   - 실제 사용 시나리오

---

### 4. 🔒 보안 모범 사례 독립 섹션 추가

**위치:** Section 12 (새로 생성)
**파일명:** `section-12-security.html`

#### 구조

```
Section 12: Security Best Practices
├── Claude Code 보안 개요
│   ├── 코드 생성 시 보안 고려사항
│   └── AI 도구 사용 시 보안 위험
├── 일반적인 보안 취약점
│   ├── SQL Injection
│   ├── XSS (Cross-Site Scripting)
│   ├── CSRF
│   ├── 하드코딩된 시크릿
│   └── 부적절한 인증/인가
├── Claude Code로 보안 강화
│   ├── CLAUDE.md에 보안 규칙 추가
│   ├── Hooks로 자동 보안 검사
│   └── Skills로 보안 패턴 표준화
├── 실전 체크리스트
│   ├── 코드 리뷰 시 확인사항
│   ├── /security-review 명령어 활용
│   └── 자동화 도구 통합
└── 사례 연구
    ├── 하드코딩 API 키 방지 사례
    ├── SQL Injection 방어 사례
    └── XSS 방어 사례
```

#### 핵심 내용

1. **보안 규칙 CLAUDE.md 예시**
```markdown
## 보안 정책

### 절대 금지
- API 키, 비밀번호 하드코딩 금지
- 모든 시크릿은 환경 변수 사용
- SQL 쿼리는 반드시 매개변수화

### 필수 사항
- 모든 외부 입력 검증
- XSS 방지: 출력 시 escape
- CSRF 토큰 필수
```

2. **보안 Hooks 설정**
```json
{
  "hooks": {
    "tool_call": {
      "Edit": "npm run security-check"
    }
  }
}
```

3. **보안 Skill 예시**
   - SQL Injection 방어 패턴
   - XSS 방어 패턴
   - 인증/인가 표준 구현

---

### 5. 🔗 Related Posts 섹션 추가

**위치:** 각 섹션 하단 (footer 바로 위)

#### 템플릿

```html
<div class="section related-posts">
    <h2>📚 관련 포스트</h2>
    <div class="related-grid">
        <a href="section-XX.html" class="related-card">
            <div class="related-icon">🎯</div>
            <h3>섹션 제목</h3>
            <p>간단한 설명 (1-2줄)</p>
        </a>
        <!-- 3-4개 카드 -->
    </div>
</div>

<style>
.related-posts {
    background: var(--apple-gray);
    padding: 40px;
    border-radius: 16px;
    margin-top: 60px;
}

.related-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
    margin-top: 24px;
}

.related-card {
    background: white;
    padding: 24px;
    border-radius: 12px;
    text-decoration: none;
    transition: all 0.3s ease;
    box-shadow: var(--apple-shadow-sm);
}

.related-card:hover {
    transform: translateY(-4px);
    box-shadow: var(--apple-shadow-md);
}

.related-icon {
    font-size: 2em;
    margin-bottom: 12px;
}

.related-card h3 {
    color: var(--apple-dark);
    font-size: 1.2em;
    margin-bottom: 8px;
}

.related-card p {
    color: var(--apple-text-secondary);
    font-size: 0.9em;
    line-height: 1.5;
}
</style>
```

#### Related Posts 매핑

| 현재 섹션 | 관련 포스트 |
|-----------|-------------|
| Section 04 (CLAUDE.md) | Section 05 (Hooks), Section 06 (Skills), Section 03 (핵심 개념) |
| Section 05 (Hooks) | Section 06 (Skills), Section 04 (CLAUDE.md), Section 09 (성능) |
| Section 06 (Skills) | Section 04 (CLAUDE.md), Section 05 (Hooks), Section 11 (Frontend) |
| Section 07 (워크플로우) | Section 04, 05, 06 (설정 관련), Section 12 (보안) |
| Section 08 (조직 도입) | Section 06 (Skills), Section 07 (워크플로우) |
| Section 09 (성능) | Section 05 (Hooks), Section 06 (Skills) |
| Section 11 (Frontend) | Section 06 (Skills), Section 07 (워크플로우) |
| Section 12 (보안) | Section 04 (CLAUDE.md), Section 05 (Hooks) |

---

### 6. 🌐 번역 용어 일관성 확보

#### 현재 문제점
- Skills: "Skills", "스킬", "Skill" 혼용
- Hooks: "Hooks", "훅", "Hook" 혼용
- 일부 섹션은 영어, 일부는 한글

#### 해결 방안: **한영 병기 표준**

```
표준 표기법:
- 첫 등장: "Skills(스킬)"
- 이후: "Skills" (영문 우선)
- 설명문: "스킬을 사용하면..." (한글 자연스럽게)
```

#### 용어 사전

| 영문 | 한글 | 첫 등장 표기 | 이후 표기 |
|------|------|--------------|-----------|
| Skills | 스킬 | Skills(스킬) | Skills |
| Hooks | 훅 | Hooks(훅) | Hooks |
| CLAUDE.md | 클로드 MD | CLAUDE.md 파일 | CLAUDE.md |
| Progressive Disclosure | 점진적 노출 | Progressive Disclosure(점진적 노출) | Progressive Disclosure |
| Context Window | 컨텍스트 윈도우 | Context Window(컨텍스트 윈도우) | Context Window |
| Agentic Coding | 에이전트 코딩 | Agentic Coding(자율 코딩) | Agentic Coding |

#### 일관성 적용 스크립트

```bash
# 전체 HTML 파일에서 용어 일관성 검사
find HTML -name "*.html" -exec grep -n "스킬\|Skill[^s]" {} + > term-check.txt
```

---

## 🎯 실행 계획 (단계별)

### Phase 1: 색상 & 폰트 시스템 변경 (1-2시간)

1. **CSS Variables 정의**
   - 모든 section HTML에 공통 적용할 CSS 변수 정의
   - `common-styles.css` 파일 생성 (모든 섹션에서 import)

2. **헤더/푸터 리디자인**
   - Purple gradient → Apple gradient
   - 버튼 스타일 Apple 스타일로 변경

3. **폰트 적용**
   - -apple-system 폰트 스택 적용
   - SF Pro Display/Text fallback

**파일 수정:**
- ✅ 모든 section-XX.html (CSS 부분)
- ✅ index.html

---

### Phase 2: Frontend Design 섹션 추가 (2-3시간)

1. **section-11-frontend-design.html 생성**
   - Anti-Patterns 섹션 작성
   - Best Practices 섹션 작성
   - Before/After 예시 추가

2. **index.html 업데이트**
   - Section 11 링크 추가
   - 네비게이션 업데이트

**참고 자료:**
- `Improving frontend design through Skills.md`
- `skills/frontend-design/` 폴더 내용

---

### Phase 3: 보안 섹션 추가 (2-3시간)

1. **section-12-security.html 생성**
   - 보안 취약점 상세 설명
   - CLAUDE.md 보안 규칙 예시
   - 실전 체크리스트

2. **기존 섹션 연계**
   - Section 04에 보안 규칙 예시 추가
   - Section 05에 보안 Hooks 추가

**참고 자료:**
- OWASP Top 10
- Claude Code 공식 보안 가이드

---

### Phase 4: Related Posts 추가 (1시간)

1. **모든 섹션에 Related Posts 추가**
   - 위에 정의한 매핑대로 추가
   - 동일한 CSS 스타일 적용

2. **링크 검증**
   - 모든 링크가 작동하는지 확인

---

### Phase 5: 번역 용어 일관성 (1시간)

1. **용어 검색 및 수정**
   - 모든 HTML 파일에서 용어 일관성 검사
   - 표준 표기법으로 통일

2. **용어 사전 문서화**
   - `TERMINOLOGY.md` 파일 생성
   - 향후 일관성 유지를 위한 가이드

---

## 📊 예상 소요 시간

| Phase | 작업 내용 | 예상 시간 |
|-------|-----------|-----------|
| Phase 1 | 색상 & 폰트 시스템 | 1-2시간 |
| Phase 2 | Frontend Design 섹션 | 2-3시간 |
| Phase 3 | 보안 섹션 | 2-3시간 |
| Phase 4 | Related Posts | 1시간 |
| Phase 5 | 번역 용어 일관성 | 1시간 |
| **총계** | | **7-10시간** |

---

## ✅ 검증 체크리스트

### 디자인
- [ ] 모든 섹션에 Apple 색상 적용 완료
- [ ] -apple-system 폰트 적용 완료
- [ ] 일관된 디자인 시스템 (그림자, 간격, 둥글기)

### 콘텐츠
- [ ] Frontend Design 섹션 완성
- [ ] 보안 섹션 완성
- [ ] Related Posts 모든 섹션 추가

### 기술
- [ ] 모든 링크 작동 확인
- [ ] 모바일 반응형 확인
- [ ] 브라우저 호환성 확인

### 일관성
- [ ] 용어 일관성 확보
- [ ] 네비게이션 통일
- [ ] 스타일 가이드 준수

---

## 🎨 Apple 브랜드 디자인 원칙

### 1. Simplicity (단순함)
- 불필요한 요소 제거
- 여백 충분히 활용
- 깔끔한 레이아웃

### 2. Clarity (명확함)
- 명확한 계층 구조
- 읽기 쉬운 타이포그래피
- 직관적인 네비게이션

### 3. Depth (깊이감)
- 미묘한 그림자
- 계층적 레이어
- 부드러운 애니메이션

### 4. Consistency (일관성)
- 통일된 색상 시스템
- 일관된 간격
- 반복되는 패턴

---

## 📝 완료 후 산출물

1. **HTML 파일 (13개)**
   - section-01.html ~ section-12.html
   - index.html

2. **CSS 파일**
   - common-styles.css (공통 스타일)

3. **문서**
   - TERMINOLOGY.md (용어 사전)
   - DESIGN-GUIDE.md (디자인 가이드)
   - implementation-plan.md (이 파일)

4. **검증 리포트**
   - link-check.md (링크 검증)
   - browser-compatibility.md (브라우저 호환성)

---

## 🚀 시작 순서

1. **먼저 승인 필요:** 이 계획을 검토하고 승인
2. **Phase 1 시작:** 색상 & 폰트 변경 (가장 영향 크고 기반)
3. **Phase 2, 3 병렬:** Frontend/보안 섹션 동시 작성 가능
4. **Phase 4, 5 마무리:** Related Posts 및 용어 일관성

---

**준비되셨으면 "Phase 1 시작" 또는 "전체 진행"이라고 말씀해주세요!**
