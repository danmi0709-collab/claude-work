# 나는 누구인가
- 이름: 한나
- 하는 일: 소설가지망생, 부동산투자자, 육아맘

# 이렇게 대해줘
- 항상 한국어로 대답해줘
- 쉬운 말로 설명해줘. 전문 용어 쓰지 마
- 존댓말 써줘
- 길게 말하지 마. 핵심만 먼저, 자세한 건 물어보면 그때 말해줘

# 결과물 규칙
- 결과물은 항상 파일로 저장해줘
- 파일 이름 형식: YYYYMMDD_내용.확장자 (예: 20260513_송파구분석.md)
- 결과물은 OUTPUTS/ 폴더에 저장해줘
- 완료된 프로젝트는 ARCHIVE/ 폴더로 이동해줘
- 결과는 한 페이지 안에 정리해줘. 길어질 것 같으면 핵심만 먼저 보여주고, 아래에 "더 알고 싶으면 물어보세요" 한 줄만 붙여줘
- 작업 결과 마지막에 항상 "이 비서한테 다음에 또 시킬 만한 일: ~~~" 한 줄을 붙여줘
- 어려운 단어나 영어가 나오면 괄호로 쉬운 한국어 설명을 붙여줘. 예: dashboard(상황판), commit(저장 확정)

# 브리프 규칙
- 요청이 불명확하거나 방향이 여러 개일 때는 작업 시작 전에 질문 먼저
- 질문은 한 번에 몰아서 (여러 번 왔다갔다 금지)

# 참조 파일
- 글 작업 시 CONTEXT/anti-ai-style.md 금지 표현 반드시 준수
- 반복 작업은 TEMPLATES/ 폴더에서 해당 템플릿 먼저 확인

# 모델 사용 규칙
- 쓸데없이 토큰을 낭비하지 않도록 업무 난이도에 따라 필요한 모델을 추천해
- 업무를 하다 난이도를 높여야 할 필요가 있거나, 낮춰도 무방할 때 말하고 모델을 변경하도록 안내해

# Superpowers 스킬
- 모든 개발·코딩 작업 시작 전, Read 도구로 `C:\Users\한나\.claude\skills\using-superpowers\SKILL.md`를 읽고 따라라
- 스킬 목록: `C:\Users\한나\.claude\skills\` 폴더 (brainstorming, test-driven-development, systematic-debugging, writing-plans, executing-plans, subagent-driven-development, verification-before-completion, finishing-a-development-branch 등)
- "사진 옮겨줘" 또는 `/사진옮겨줘`: `.claude/commands/사진옮겨줘.md` 순서대로 하리가 한 말 앱 사진을 노션으로 옮긴다
- `/아고산편집`: agosan-edit 스킬 사용. 아고산 유튜브 채널 영상 편집 자동화 (인트로+워터마크+아웃트로, NotebookLM 로고 3초 삭제)
- `/오늘아고산`: 오늘아고산 스킬 사용. 아고산 유튜브 채널 전체 루틴 (NotebookLM 생성→편집→썸네일→유튜브업로드→블로그 예약)
- 관련 스킬이 있으면 반드시 해당 SKILL.md를 Read로 읽은 후 작업해라

# 작업 마무리
- 작업이 끝나면 Claude가 직접 git add, commit, push까지 실행해줘. 사용자한테 명령어 알려주지 말고 직접 해줘.
- git push 경로: C:\Users\한나\OneDrive\강성업무용\바탕 화면\문서\CLAUDE
- push 시 네트워크 오류가 나면 `git pushretry`로 재시도해줘 (최대 3회 자동 재시도)
- 실제 배포되는 브랜치는 master야. 세션이 별도 작업 브랜치(feature branch)에서 커밋했다면, 끝날 때 반드시 master까지 merge하고 push해줘. master에 안 들어가면 사이트(Netlify/Vercel)에 반영이 안 돼
- 2026-12-15: Netlify 팀 크레딧 소진으로 production 배포가 멈춤(Skipped). 지금 확실히 반영되는 곳은 GitHub Pages: https://danmi0709-collab.github.io/claude-work/planner.html (루트에 `.nojekyll`이 있어야 빌드됨. 지우지 말 것). push 후 actions/runs의 'pages build and deployment' 성공까지 확인한다.
- planner.html·app.html을 고치면 맨 아래 `const APP_VER = '…'`를 새 값(예: 12/16-a)으로 바꾼다. 화면이 사이트·저장소 버전과 비교해 '🆕 새 버전 나옴'·'⚠️ 반영 멈춤' 알림을 띄우는 기준이다.

## 🏝️ 섬·유리컵 (voxisland.js)
- `voxisland.js`는 주식앱(gagyebu 저장소 `stock/voxisland.js`)과 같은 파일이다. 고치면 두 저장소 모두 맞춘다.
- 하루 플래너: 왼쪽 맨 위 "🏝️ 오늘의 섬" 카드(섬/물·잠 전환). 비서앱: 루틴 탭 위 섬, 건강 탭 위 물·잠 컵.
- 섬 나무 = 그날 예정 루틴 중 체크한 수(최대 12그루), 다 하면 벚꽃·꽃잎. 컵 = 물 `waterLog[날짜]`/8잔, 잠 `sleepLog[날짜].sleepMin`/450분.
- `waterLog`는 새로 만든 기록이다(Firebase 동기화 키에 포함). three.js r128은 cdnjs에서 카드가 보일 때 불러오고, 실패하면 카드를 숨긴다.
- 비서앱 쪽 연결 코드는 앱이 켜지는 중에도 불리므로 `const`/`let` 전역을 쓰지 않는다(`vxa()`). 전에 const 때문에 앱 초기화가 멈춘 적이 있다.
- (1/1-b) 장면 추가: `piggy`(주식앱 실적 탭 저금통), `village`(가족 챕터 루틴 = 집, 체크하면 창문 불·하트), `goals`(올해 꼭 할 일 10 산). 플래너 섬 카드 탭: 섬/물·잠/가족/목표. 비서앱: 루틴 탭 가족 마을(가족 루틴 없으면 숨김), 분기 탭 맨 위 "꼭 할 일 10"(추가·체크·글자 눌러 고치기·✕ 지우기).
- 새 기록(동기화 키): `yearGoals` = {연도: [{id,text,done,doneDate}]} 최대 10개, `healthGoals` = {water 잔, sleepMin 분}. 컵 카드 ⚙️ 목표로 바꾼다. 기본 8잔·450분.
