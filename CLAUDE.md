# AI Morning Briefing — 프로젝트 하네스

## 프로젝트 개요

매일 아침 AI 전략 브리핑을 자동 수집·생성하는 프로젝트입니다.

- **저장 경로**: `C:\Users\STZ337\Documents\GitHub\NewsLetter`
- **출력 형식**: `YYYY-MM-DD_AI_Morning_Briefing.html`
- **실행 주기**: 매일 오전 자동 실행 (Claude Code Routine)
- **GitHub**: https://github.com/mod305/AI_newsletter

---

## 핵심 실행 원칙

### 날짜 기준
- 오늘 날짜 먼저 확인 → 모든 기사에 발행일 명시
- **72시간(3일) 이내** 기사만 포함
- 날짜 불분명 or 3일 초과 → 무조건 제외
- 빈 섹션 = "오늘 주요 업데이트 없음" 표기 (오래된 기사로 채우기 금지)

### 수집 도구 규칙
| 소스 | 도구 |
|------|------|
| Threads (@choi.openai) | Chrome MCP 직접 사용 |
| GeekNews (news.hada.io) | WebFetch 또는 Chrome MCP |
| HuggingFace Papers | WebFetch (`/papers/date/YYYY-MM-DD`) |
| GitHub Trending | WebFetch (`/trending?since=daily`) |
| 일반 뉴스 | WebSearch |

**서브에이전트(Agent 도구)에 브라우저 수집 절대 위임 금지** — Chrome MCP 인증 정보 접근 불가.

---

## 수집 순서 (효율 최적화)

```
1. WebSearch 병렬 실행 (4개 동시)
   ├── "AI news [날짜] Claude ChatGPT Gemini latest"
   ├── "The Rundown AI [날짜]"
   ├── "AI agent tools [날짜] new release"
   └── "AI research paper arxiv [날짜]"

2. WebFetch 병렬 실행 (2개 동시)
   ├── HuggingFace Papers 오늘 날짜
   └── GitHub Trending daily

3. Chrome MCP 순차 실행
   ├── tabs_context_mcp (createIfEmpty: true)
   ├── navigate → https://www.threads.com/@choi.openai
   ├── ESC 팝업 닫기 → javascript_tool로 게시물 수집 (최근 3일 이내 5개)
   ├── navigate → https://news.hada.io → javascript_tool로 AI 글 추출
   └── tabs_close_mcp

4. HTML 생성 → Write 저장
```

---

## HTML 형식 규칙

기존 파일 형식 참조: `2026-04-15_AI_Morning_Briefing.html` (기준 템플릿)

### 필수 섹션 (순서 고정)
1. **📡 메신저** — 주요 뉴스 & 이슈 (3~4개)
2. **🔍 발견자** — @choi.openai Threads 게시물 (2~3개)
3. **⚡ 대행자** — GeekNews AI 섹션 (3~5개)
4. **🔬 연구자** — HuggingFace Papers (3~5개)
5. **📰 그 외 GeekNews** — GeekNews 추가 픽 (2~3개)
6. **📦 GitHub 트렌딩** — AI 관련 레포 (6~8개)
7. **🎮 모바일 게임 AI** — 72시간 이내 기사 or "오늘 주요 업데이트 없음"
8. **📋 핵심 요약** — 6칸 summary-grid

### news-meta 형식
```html
<div class="news-meta">출처: [소스명] | [YYYY-MM-DD 또는 "약 N시간 전"]</div>
```

---

## 자주 쓰는 CSS 클래스

```css
.label-hot   /* 검정 배경 HOT 뱃지 */
.label-new   /* 회색 배경 NEW 뱃지 */
.label-warn  /* 빨간 배경 경고 뱃지 */
.callout-gray  /* 왼쪽 검정 border 박스 (CHOI 코멘트, 시사점) */
.tip-box     /* 왼쪽 회색 border 박스 (실무 팁) */
.github-card /* GitHub 레포 카드 */
.summary-grid  /* 2열 요약 그리드 */
```

---

## 파일 저장 후 검증

```bash
ls -lh [SAVE_PATH]/YYYY-MM-DD_AI_Morning_Briefing.html
# 파일 크기 25KB 이상이면 정상
```

---

## 민감 파일 주의

- `threads_api_token.txt` — Threads API 토큰 보관, **git 커밋 금지**
- `.claude/` — 로컬 Claude 설정, **git 커밋 금지**
- `.tmp.*` — 임시 파일, **git 커밋 금지**

---

## Chrome MCP 수집 팁

### Threads 팝업 처리
```
navigate → screenshot → 팝업 확인 → key("Escape") → javascript_tool로 추출
```

### javascript_tool 게시물 추출 패턴
```javascript
const posts = document.querySelectorAll('[data-pressable-container]');
let results = [];
posts.forEach((post, i) => {
  if (i < 8) results.push(`--- Post ${i+1} ---\n${post.innerText.substring(0, 600)}`);
});
results.join('\n\n');
```

### GeekNews WebFetch 추출
`news.hada.io` 차단 시 → Chrome MCP navigate → javascript_tool 사용:
```javascript
document.body.innerText.substring(0, 5000)
```

---

## 브랜드 & 발행 정보

```
브랜드: 🧱 Bricks Studio | AI 전략 리서치팀 발행
Vol: Vol. YYYY-MM-DD
푸터: Threads (@choi.openai) · GeekNews · HuggingFace Papers · GitHub Trending
```
