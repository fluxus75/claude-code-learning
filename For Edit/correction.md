# HTML 콘텐츠 검토 및 수정사항

**검토일:** 2025년 12월 29일
**검토 범위:** HTML 폴더 내 모든 섹션 (index.html, section-01 ~ section-10)
**원본 소스:** MD 파일들

---

## 1. 구조적 문제

### 1.1 소스 MD 파일과 HTML 섹션 간 매핑 불일치

**문제점:**
HTML 파일들은 10개의 섹션으로 구성되어 있으나, 원본 MD 파일의 내용과 직접적인 1:1 매핑이 명확하지 않습니다.

**현재 HTML 구조:**
- Section 01: Claude Code란?
- Section 02: 설치 및 시작
- Section 03: 핵심 개념 5가지
- Section 04: CLAUDE.md 설정
- Section 05: Hooks 활용
- Section 06: Skills 구축
- Section 07: 실전 워크플로우
- Section 08: 조직 전체 도입
- Section 09: 성능 최적화 팁
- Section 10: 자주 묻는 질문

**원본 MD 파일들:**
- Introduction to agentic coding.md
- Key benefits of transitioning to agentic coding.md
- Claude Code 강의 (Anthrophic).md
- Claude Code Hooks (Claude Blog).md
- Using CLAUDE.md files - Customizing Claude Code for your codebase.md
- Claude Skills Guide (Claude Blog).md
- How to create Skill.md
- Improving frontend design through Skills.md
- Build responsive web layouts.md
- Fix software bugs faster with Claude.md
- How to integrate APIs seamlessly.md
- How to scale agentic coding across your engineering organization.md
- Optimize code performance quickly.md
- Identifying security vulnerabilities in your code.md
- Beyond permission prompts - making Claude Code more secure and autonomous.md

**수정 제안:**
각 HTML 섹션 상단에 원본 소스 MD 파일명을 명시하여 추적성을 확보해야 합니다.

---

## 2. 콘텐츠 정확성 문제

### 2.1 Skills 섹션 (section-06.html)

**문제 1: Skill 구조 예시의 부정확함**

HTML에 표시된 내용:
```
skills/
└── markdown-to-html/
    ├── SKILL.md           # Skill 설명 문서
    ├── converter.js       # 구현 코드
    └── references/
        ├── example.md     # 예시 마크다운
        └── example.html   # 예상 결과
```

**원본 MD 파일 기준 정확한 구조:**
```
skills/
└── skill-name/
    ├── SKILL.md           # 핵심 설명 및 instructions
    └── references/        # 선택적 참조 문서들
        ├── dashboards.md
        ├── finance.md
        └── product.md
```

**수정 사항:**
- Skills는 실행 코드 파일(converter.js)을 반드시 포함하지 않음
- SKILL.md와 references/ 폴더가 핵심 구조
- References는 on-demand 문서로, 상세 테이블 스키마나 쿼리 패턴 등을 포함

**문제 2: SKILL.md 템플릿의 불완전함**

HTML에서 제시한 템플릿에는 **YAML frontmatter가 누락**되어 있습니다.

**올바른 SKILL.md 구조:**
```yaml
---
name: skill-name
description: "명확한 triggering 조건과 기능 설명"
license: (선택사항)
---

# Skill: 제목

## 설명
...

## 사용 방법
...
```

이 YAML frontmatter의 `description` 필드가 Claude가 skill을 언제 로드할지 결정하는 가장 중요한 요소입니다.

**문제 3: Skill 사용 명령어 오류**

HTML 예시:
```bash
claude
/skill markdown-to-html --input file.md --output file.html
```

**문제점:**
- `/skill` 명령어는 Claude Code의 실제 명령어가 아닙니다
- Skills는 대화 중 자동으로 triggering되며, 사용자가 명시적으로 호출하는 방식이 아닙니다
- 단, Claude.ai에서는 "use the [skill-name] skill" 형태로 명시적 요청 가능

**수정 제안:**
```
Skills는 대화 중 자동으로 활성화됩니다.
예: "마크다운 파일을 HTML로 변환해줘"라고 요청하면
Claude가 자동으로 markdown-to-html skill을 로드합니다.
```

---

### 2.2 코드 블록 표시 오류

**문제:**
section-06.html의 375번째 라인 근처:
```html
<div class="code-block"><code">skills/
```

**수정:**
```html
<div class="code-block"><code>skills/
```

닫는 따옴표가 잘못 위치했습니다.

---

### 2.3 설치 명령어 불일치

**HTML 전반에 걸친 설치 명령어:**
```bash
npm install -g @anthropic-ai/claude-code
```

**원본 MD 파일 (Claude Skills Guide):**
```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**분석:**
- 두 가지 설치 방법이 모두 유효할 수 있으나, 일관성 부족
- 공식 문서 확인 필요
- README.md에 설치 방법 명시 권장

**수정 제안:**
HTML의 footer나 설치 섹션에 두 가지 방법 모두 명시:
```
설치 방법 1 (npm):
npm install -g @anthropic-ai/claude-code

설치 방법 2 (shell script):
curl -fsSL https://claude.ai/install.sh | bash
```

---

## 3. 디자인 일관성 문제

### 3.1 폰트 선택의 아이러니

**문제:**
HTML 파일들은 모두 다음 폰트를 사용:
```css
font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
```

**아이러니:**
"Improving frontend design through Skills.md" 파일에서는 **Inter, Roboto, Arial 같은 generic 폰트를 피하라**고 강조하고 있으나, 정작 HTML 가이드 자체는 generic 폰트(Segoe UI)를 사용하고 있습니다.

**원본 MD의 권장사항:**
```
Avoid using boring, generic fonts. Never use: Inter, Roboto, Open Sans, Lato, default system fonts

Good choices:
- Code aesthetic: JetBrains Mono, Fira Code, Space Grotesk
- Editorial: Playfair Display, Crimson Pro
- Technical: IBM Plex family, Source Sans 3
- Distinctive: Bricolage Grotesque, Newsreader
```

**수정 제안:**
HTML 가이드가 자체적으로 frontend design best practices를 구현하도록 폰트 변경:
```css
font-family: 'IBM Plex Sans', 'Space Grotesk', sans-serif;
```

### 3.2 색상 선택

**현재 사용 색상:**
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

**원본 MD의 경고:**
```
Avoid generic AI-generated aesthetics:
- Clichéd color schemes (particularly purple gradients on white backgrounds)
```

**분석:**
HTML 가이드가 "피해야 할 전형적인 AI 생성 스타일"을 정확히 사용하고 있습니다.

**수정 제안:**
1. **교육적 아이러니로 활용:** HTML에 메타 설명 추가
   ```html
   <!--
   주의: 이 가이드는 교육 목적으로 전형적인 디자인을 사용합니다.
   실제 프로덕션에서는 Improving frontend design through Skills.md의
   원칙을 따라 더 독창적인 디자인을 구현하세요.
   -->
   ```

2. **실제로 개선:** Anthropic 브랜드 컬러 사용
   ```css
   /* Anthropic Brand Colors */
   --dark: #141413;
   --light: #faf9f5;
   --accent-orange: #d97757;
   --accent-blue: #6a9bcc;
   ```

---

## 4. 기술적 오류

### 4.1 HTML 속성 오류

**위치:** section-06.html, 라인 375, 384, 442, 495 등

**문제:**
```html
<div class="code-block"><code">...</code></div>
```

**수정:**
```html
<div class="code-block"><code>...</code></div>
```

모든 code 태그의 열기 부분에서 불필요한 따옴표 제거 필요.

---

## 5. 누락된 콘텐츠

### 5.1 Frontend Design 관련 섹션 누락

**원본 MD 파일:**
- "Improving frontend design through Skills.md" (중요도 높음)
- "Build responsive web layouts.md"

**HTML 구조:**
- Section 07 "실전 워크플로우"에 일부만 포함된 것으로 추정
- 독립적인 섹션으로 분리되지 않음

**수정 제안:**
Section 06 "Skills 구축" 다음에 "Section 06-1: Frontend Design Skills"를 추가하여 다음 내용 포함:
1. Generic AI Output Problem
2. Typography, Color, Motion, Backgrounds 최적화
3. Frontend Aesthetics Skill 구조
4. web-artifacts-builder skill 예시

### 5.2 보안 관련 콘텐츠 누락

**원본 MD:**
- "Beyond permission prompts - making Claude Code more secure and autonomous.md"
- "Identifying security vulnerabilities in your code.md"

**HTML:**
- Section 07 또는 Section 09에 일부 언급만 있을 가능성
- 독립 섹션 없음

**제안:**
보안은 중요한 주제이므로 별도 섹션 추가 권장

---

## 6. 번역 및 용어 일관성

### 6.1 영어-한국어 혼용

**일관성 부족 사례:**
- "Skills" vs "스킬" - 혼용
- "Hooks" vs "훅" - 혼용
- "CLAUDE.md" - 항상 영어 (올바름)

**제안:**
용어 사전 작성 및 일관된 사용:
- Skills → Skills (영어 유지)
- Hooks → Hooks (영어 유지)
- 단, 문맥에 따라 "Skills를", "Hooks를" 등 조사 붙이기

### 6.2 기술 용어 번역

**부자연스러운 번역:**
- "Progressive disclosure" → "점진적 공개" (HTML에 누락)
- "Context window" → "컨텍스트 윈도우" (일관성 필요)

---

## 7. 메타데이터 및 참조

### 7.1 날짜 정보 불일치

**원본 MD 파일들:**
- Date: November 12, 2025
- Date: December 2, 2025
- Date: October 10, 2025

**HTML:**
- 최종 업데이트: 2025년 12월 (footer)

**문제:**
각 섹션의 원본 작성 날짜 정보 손실

**제안:**
각 섹션 footer에 원본 블로그 포스트 날짜 명시

### 7.2 Related Posts 누락

**원본 MD:**
많은 파일들이 "Related Posts" 섹션 포함

**HTML:**
Related Posts 정보 완전 누락

**제안:**
각 섹션 하단에 "관련 글" 섹션 추가:
```html
<div class="related-posts">
    <h3>📚 관련 글</h3>
    <ul>
        <li><a href="...">...</a></li>
    </ul>
</div>
```

---

## 8. 긴급 수정 필요 항목 요약

### 높은 우선순위 (즉시 수정)

1. **section-06.html 코드 블록 속성 오류** (line 375, 384, 442, 495 등)
2. **SKILL.md 구조에 YAML frontmatter 추가**
3. **Skill 명령어 사용법 수정** (/skill 명령어 제거)
4. **Skills 폴더 구조 예시 정확성 개선**

### 중간 우선순위 (개선 권장)

5. **설치 명령어 일관성 확보**
6. **각 섹션과 원본 MD 파일 매핑 명시**
7. **Frontend Design 관련 섹션 추가**
8. **Related Posts 섹션 추가**

### 낮은 우선순위 (장기 개선)

9. **폰트 선택 개선** (자체 best practices 적용)
10. **색상 스킴 개선** (generic purple gradient 탈피)
11. **번역 용어 일관성 확보**
12. **보안 관련 독립 섹션 추가**

---

## 결론

HTML 가이드는 전반적으로 잘 구성되어 있으나, 다음 핵심 문제들이 발견되었습니다:

1. **기술적 정확성:** Skills 구조와 사용법에 대한 오해
2. **원본 충실성:** MD 파일의 핵심 개념들이 HTML에서 누락되거나 단순화됨
3. **자기 모순:** Frontend design best practices를 설명하면서 정작 자체 디자인은 그 원칙을 위반

가장 중요한 수정은 **Skills 섹션의 기술적 정확성 확보**입니다. 이는 사용자가 잘못된 방법으로 Skills를 구축하게 만들 수 있는 직접적인 오류입니다.
