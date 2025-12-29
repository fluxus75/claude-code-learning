# Claude Blog Project Context

당신의 Claude Code 블로그는 Anthropic의 Claude Code, agentic coding, 그리고 관련 기능들에 대한 심층적인 가이드와 사용 사례를 다루는 문서 저장소입니다.

## 프로젝트 개요

이 프로젝트는 다음과 같은 주제를 다루는 마크다운 기반 블로그 콘텐츠입니다:
- **Agentic Coding**: Claude Code의 자율적 작업 실행 능력
- **Configuration & Customization**: Hooks, CLAUDE.md, Skills를 통한 커스터마이제이션
- **Practical Workflows**: 버그 수정, API 통합, 성능 최적화, 보안 분석
- **Organizational Scale**: 팀 전체에 agentic coding 도입하기
- **Frontend Design**: Skills를 활용한 고급 프론트엔드 설계

## 주요 콘텐츠 카테고리

### 1. 핵심 개념 (Introduction & Overview)
- Introduction to agentic coding
- Key benefits of transitioning to agentic coding
- Claude Code 강의 (Anthropic)

### 2. Configuration & Tools
- Claude Code Hooks 가이드
- CLAUDE.md 파일 커스터마이제이션
- Claude Skills 가이드

### 3. 실전 적용 가이드
- Fix software bugs faster with Claude
- How to integrate APIs seamlessly
- Optimize code performance quickly
- Identifying security vulnerabilities
- Build responsive web layouts
- Improving frontend design through Skills

### 4. 조직 확대 (Scaling)
- How to scale agentic coding across your engineering organization

## 파일 형식 및 규칙

### 마크다운 구조
모든 파일은 다음의 메타데이터와 구조를 따릅니다:

```markdown
# 제목

**Category:** (Coding, Agents, etc.)
**Product:** (Claude Code, Claude apps, etc.)
**Date:** Month DD, YYYY
**Reading time:** X min

---

## 개요
간단한 요약 (한국어 또는 영어)

---

## 섹션들
내용...
```

### 작성 스타일
- 명확하고 실용적인 언어 사용
- 실제 사용 사례와 예시 포함
- 단계별 가이드 형식 (How to...)
- FAQ 섹션으로 마무리
- 코드 예시는 마크다운 펜스(```)로 감싸기
- 내부 링크 및 관련 포스트 참조

## 콘텐츠 작성 팁

### 새 글 작성 시 고려사항
1. **대상 독자**: 개발자, 엔지니어링 리더, 프로덕트 매니저
2. **실용성**: 읽은 후 바로 적용할 수 있는 내용
3. **진행도**: 초급(개념) → 중급(설정) → 고급(스케일링)
4. **예시**: 가능한 한 구체적인 코드 예시 포함

### 자주 다루는 주제들
- Claude Code 설치 및 실행: `npm install -g @anthropic-ai/claude-code` 및 `claude` 명령
- CLAUDE.md 파일 생성: `/init` 명령 활용
- Hooks 설정: JSON 설정 파일 예시
- Skills 구조: SKILL.md와 references/ 디렉토리
- 성공 사례: Rakuten (7시간 자율 구현), Ramp (1M+ LOC in 30 days)

## 관련 커맨드 및 도구

### Claude Code 기본 명령
```bash
claude                    # Claude Code 세션 시작
claude /init             # CLAUDE.md 자동 생성
claude /security-review  # 보안 취약점 분석
claude --sandbox         # 샌드박스 모드 실행
```

### Git 워크플로우
모든 콘텐츠 변경사항은 git으로 관리되며, 기사 추가/수정 시 명확한 커밋 메시지 사용

## 콘텐츠 구성 가이드

### 소개 글 (Introduction)
- 문제점 설명 (Problem)
- 기존 해결 방법 (How most... happens)
- 새로운 접근법 (New Approach with Claude)
- 실행 방법 (Getting Started)
- FAQ

### How-to 글
- 개요 (Overview)
- 전통적 방법 설명 (Traditional Approach)
- Claude와 함께하는 방법 (With Claude)
- 단계별 가이드
- 실제 사례
- FAQ

## 기타 주의사항

### 언어
- 주로 영어 사용 (일부 한국어 섹션/메모 포함 가능)
- 분명하고 간결한 표현
- 기술 용어는 정확하게

### 링크 및 참조
- 관련 글들은 하단의 "Related Posts" 섹션에 포함
- Anthropic 공식 문서/블로그로의 링크 활용

### 콘텐츠 업데이트
- Claude Code 기능 업데이트 시 해당 포스트 수정
- 새로운 사례 또는 통계 추가 시 날짜 업데이트
- 구식 정보는 명확히 표시

## 성공 지표

좋은 블로그 포스트는:
1. 명확한 문제를 정의하고 해결책을 제시
2. 실제 사용 가능한 코드 예시 포함
3. 단계별 진행으로 따라하기 쉬움
4. 실제 기업 사례 또는 결과 데이터 제시
5. 독자가 바로 시작할 수 있는 방법 제공

---

## HTML 가이드 생성 규칙

HTML 폴더에 있는 가이드 파일들을 생성하거나 수정할 때는 다음 원칙을 따릅니다:

### 디자인 철학의 이중성

**이 프로젝트의 HTML 가이드는 교육용이므로 의도적으로 보수적입니다:**

**교육용 HTML 가이드 특성:**
- **시스템 폰트 사용**: 'Segoe UI', Tahoma, Geneva, Verdana (설치 불필요)
- **전형적인 색상**: 보라 그라데이션 (#667eea → #764ba2)
- **안정성 우선**: 브라우저 호환성과 가독성 최우선
- **목적**: 누구나 쉽게 접근하고 이해할 수 있는 문서

**왜 보수적인가?**
- ❌ 실험적 디자인 X
- ❌ 화려한 애니메이션 X
- ✅ 안정적이고 읽기 쉬운 디자인 O
- ✅ 브라우저 호환성 우선 O

**하지만 실제 프로덕션 프로젝트에서는:**

`Improving frontend design through Skills.md` 문서의 원칙을 따라야 합니다:
- Generic 폰트 피하기 (Inter, Roboto, Arial, Open Sans 등)
- 전형적인 purple gradient 피하기
- 독창적이고 차별화된 디자인 추구

### HTML 가이드 디자인 시스템

```css
/* Color Palette */
--primary: #667eea;
--secondary: #764ba2;
--background: #ffffff;
--text: #333333;
--code-bg: #2d2d2d;

/* Typography */
--font-body: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
--font-code: 'Courier New', monospace;

/* Spacing */
--space-base: 20px;
--space-lg: 40px;

/* Layout */
--container-max-width: 900px;
--line-height: 1.8;
```

### 일관된 CSS 클래스

새 HTML 섹션 추가 시 다음 클래스를 사용:
- `.header` - 섹션 제목
- `.breadcrumb` - 네비게이션
- `.content` - 본문
- `.section` - 내용 블록
- `.code-block` - 코드 예시
- `.tip-box` - 팁 박스
- `.example-box` - 예시 박스

### 코드 블록 가독성 규칙

```css
.code-block {
  background: #2d2d2d;
  color: #f8f8f2;
  padding: 15px;
  border-radius: 6px;
  overflow-x: auto;
  font-family: 'Courier New', monospace;
  font-size: 0.9em;
  margin: 10px 0;
  line-height: 1.6;
  white-space: pre-wrap;      /* 줄바꿈 유지 */
  word-wrap: break-word;       /* 긴 라인 자동 줄바꿈 */
}
```

---

## Frontend Design 원칙 (프로덕션용)

**이 원칙들은 HTML 가이드가 아닌, 실제 웹 애플리케이션 개발 시 적용하십시오.**

### 피해야 할 패턴 (Anti-Patterns)

#### 1. Generic Fonts
- ❌ **절대 사용 금지**: Inter, Roboto, Arial, Helvetica, Open Sans, Lato, Montserrat
- ❌ **기본 시스템 폰트** (프로덕션에서)
- ✅ **권장 대안**:
  - Code/Technical: JetBrains Mono, Fira Code, Space Grotesk
  - Editorial/Elegant: Playfair Display, Crimson Pro, Lora
  - Modern/Technical: IBM Plex Sans, Source Sans 3
  - Distinctive: Bricolage Grotesque, Newsreader, Cabinet Grotesk

#### 2. Clichéd Colors
- ❌ **절대 사용 금지**: Purple gradients (#667eea → #764ba2)
- ❌ Default Bootstrap blue (#007bff)
- ❌ 균등 분포된 무지개 팔레트
- ❌ 낮은 대비 파스텔
- ✅ **권장 대안**:
  - 독자적인 브랜드 컬러 시스템
  - Dominant + Accent 패턴
  - Monochromatic Depth
  - Complementary Contrast

#### 3. Predictable Layouts
- ❌ 항상 중앙 정렬, 대칭 구조만 사용
- ❌ 예측 가능한 그리드 구조
- ✅ **권장 대안**:
  - Asymmetry (의도적 불균형)
  - Overlap (요소 겹치기로 깊이감)
  - Diagonal Flow (대각선 시선 유도)
  - Grid-Breaking (주요 요소는 그리드 탈출)

### 권장 패턴 (Best Practices)

#### 1. Typography
**원칙:**
- 명확한 hierarchy (9:1 weight ratio)
- 흥미로운 폰트 pairing (Display + Monospace, Serif + Geometric Sans)
- 크기 점프: 3배 이상 차이 (1.5배 아님)
- Variable font 활용 (100/200 vs 800/900)

**예시:**
```css
/* Strong contrast (interesting) */
h1 {
  font-family: 'Space Grotesk', sans-serif;
  font-weight: 900;
  font-size: 3rem;
  letter-spacing: -0.02em;
}
body {
  font-family: 'IBM Plex Sans', sans-serif;
  font-weight: 200;
  line-height: 1.8;
}
```

#### 2. Motion & Animation
**원칙:** 한 번의 잘 조율된 순간 > 흩어진 마이크로 인터랙션

**Page Load Animation:**
```css
/* Staggered reveal */
.card {
  opacity: 0;
  transform: translateY(20px);
  animation: fadeInUp 0.6s ease-out forwards;
}

.card:nth-child(1) { animation-delay: 0.1s; }
.card:nth-child(2) { animation-delay: 0.2s; }
.card:nth-child(3) { animation-delay: 0.3s; }

@keyframes fadeInUp {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

#### 3. Backgrounds
**원칙:** 단색 배경 피하기, 깊이감 추가

**권장 기법:**
```css
/* Layered Gradients */
background:
  linear-gradient(135deg, rgba(255,107,107,0.1) 0%, rgba(74,95,127,0.1) 100%),
  linear-gradient(45deg, #f5f5f5 25%, transparent 25%);

/* Mesh Gradients (Modern) */
background:
  radial-gradient(at 20% 30%, #ff6b6b 0px, transparent 50%),
  radial-gradient(at 80% 70%, #4a5f7f 0px, transparent 50%),
  #f5f5f5;
```

### Quality Checklist

프로덕션 코드 완성 전 필수 검증:

- [ ] **NO** Inter, Roboto, Arial 폰트
- [ ] **NO** purple gradient (#667eea → #764ba2)
- [ ] **NO** default Bootstrap/Tailwind 색상
- [ ] **YES** 독창적인 폰트 선택 (명확한 근거)
- [ ] **YES** 응집력 있는 색상 시스템 (CSS variables)
- [ ] **YES** 최소 1개 이상의 애니메이션
- [ ] **YES** 배경에 깊이감 (단색 아님)
- [ ] **YES** 고유한 특성 (무엇이 기억에 남는가?)

---

## Frontend Design Skill 사용

이 프로젝트에는 `skills/frontend-design/` Skill이 포함되어 있습니다.

### Skill 활성화

**자동 활성화:**
- 웹 페이지 빌드 시
- 컴포넌트 개발 시
- HTML/CSS/JavaScript 작업 시
- React, Vue 등 프론트엔드 프레임워크 작업 시

**수동 활성화:**
```
"frontend-design skill을 사용해서 랜딩 페이지를 만들어줘"
"frontend-design 원칙을 적용해서 이 컴포넌트를 개선해줘"
```

### Skill 구조

```
skills/frontend-design/
├── SKILL.md                    # 핵심 원칙 및 workflow
├── references/
│   ├── typography.md          # 폰트 선택 가이드
│   ├── color-theory.md        # 색상 이론
│   ├── motion-design.md       # 애니메이션 패턴
│   ├── backgrounds.md         # 배경 처리 기법
│   ├── responsive.md          # 반응형 디자인
│   └── anti-patterns.md       # 피해야 할 패턴 (중요!)
└── examples/
    ├── landing-page/          # SaaS 랜딩 페이지 예시
    ├── dashboard/             # 대시보드 예시
    └── blog/                  # 블로그 레이아웃 예시
```

### Progressive Disclosure

Skill은 필요에 따라 상세 정보를 제공합니다:
- **SKILL.md**: 핵심 원칙과 빠른 참조
- **references/**: 특정 주제에 대한 심층 가이드
- **examples/**: 실제 작동하는 완성 코드

### 예상 효과

**시간 절감:**
- 랜딩 페이지 생성: 20-30분 → 5-10분 (70% 단축)
- 디자인 수정 횟수: 5-10회 → 1-2회 (80% 감소)

**품질 향상:**
- 팀 전체 디자인 일관성 확보
- "AI가 만든 것 같다"는 피드백 방지
- 독창적인 브랜드 identity 구축
