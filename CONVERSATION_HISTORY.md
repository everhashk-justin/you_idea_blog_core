# 🗂️ 블로그 생태계 핵심 대화 & 의사결정 히스토리 (CONVERSATION_HISTORY.md)

> **기록 원칙**: 매 턴 잡담을 적지 않고, **중요한 운영 상태 변경, 정책 결정, 대규모 배포·교정 마일스톤**만 날짜별로 간략히 기록합니다.  
> **역할**: 새 대화창이 열리거나 AI 모델이 전환되어도 에이전트가 핵심 맥락과 현재 상태를 놓치지 않도록 하는 영구 참조 로그입니다.

---

## 📌 현재 핵심 운영 상태 (Always-Current Snapshot)
- **개발 블로그 (`dev.ideaspot360.com`)**: 35편 라이브 / 16편 예약 (`contact.html` 추가 및 푸터 연결 완료 `f9bbf29`).
  - **애드센스 & 색인 상태**: **미신청** (`ads.txt` `pub-9298402368500516`, `about`/`privacy`/`contact` 완비). GSC 색인 `3개` 확인 → `2026-12-04` 대표 10건 색인 생성 요청 완료.
- **티스토리 (`softwin.tistory.com`)**: 119편 라이브 / 32편 예약 (`sitemap.xml` `119편` 100% 일치).
  - **애드센스 & 색인 상태**: `2026-11-27` 신청분 **거절("가치가 별로 없는 콘텐츠") 확인(`2026-12-04`)** → 2024년 구형 글(`4~44` 40편) 비공개 + 중복 글 `/60` 삭제 + 신뢰 공지 3종(`/notice/212~214`)·푸터 링크 + `<head>` 중복 `<meta>` 제거 + GSC 구형 URL 삭제 요청(`/15, /30, /33, /36, /44`) + GA4 `G-NB1GM4WTG3` 표준 태그 교체(실시간 수집 확인) 완료. **재신청 목표일: `2026-12-28 (월)`** (`2026-12-18` 중간 점검).
- **네이버 3대 블로그 (`solidlog`, `tidynote`, `infopiece`)**: 총 7편 라이브 (`tidynote` 3편, `solidlog`·`infopiece` 각 2편) / 초안 13편. (`2026-12-09` `tidynote` 3편 웹 발행 완료; 1·2편 최종 교정본 제공)
- **성과 분석 전담 (`gear`, `stock`, `markets`)**: 기어 130편 / 증시 26편 / 매크로 17편 라이브 (`stock`, `markets` `ads.txt` 실제 ID `pub-9298402368500516` 반영 완료).
- **애드센스 전체 현황**: `softwin`과 `dev` 모두 신뢰 페이지·`ads.txt`·태그 정비를 마쳤으며, **`2026-12-06`/`12-08` 색인 요청 → `2026-12-18` 중간 점검 → `2026-12-28` 재신청** 일정으로 진행 중.

---

## 📅 주요 마일스톤 및 의사결정 로그

### 2026-12-10
- **네이버 `solidlog` 3편(청년 주택드림 청약통장) 발행 준비 완료**: `naver_solidlog_03_housing_dream.md` H1 제거, `iM뱅크` 현행화, `[출처: ...]` 하단(`※ 안내 및 면책 고지` 바로 위) 배치, `03_dream_mortgage_loan_link.png` 재렌더링 → 레드팀(`c3cba01b`) `PASSED`, 게이트키퍼 `100/100`, `posts.db`(`id=1439`/`NAVER_REVISED`) 기록 후 대화창 표준 서식 제공(수동 발행 대기).

### 2026-12-09
- **`dev.ideaspot360.com` 2차 색인 요청 완료 (`2026-12-09`)**: `2026-12-08` 홈+핵심 9건 요청에 이어 잔여 9개 URL 모두 Google Search Console 색인 생성 요청 완료 (내부 링크 `e1874bc` 반영 상태).
- **네이버 `infopiece` 3편(오메가3 rTG 가이드) 발행 준비 완료**: `naver_infopiece_03_omega3_rtg.md` H1·LaTeX·금지어(`치료/예방`) 제거, `[출처: ...]` 하단(`※ 안내·유의사항` 바로 위) 이동, 4종 PNG(잘림·겹침·`□` 깨짐) 재렌더링 → 레드팀(`8a1818a8`) `PASSED`, 게이트키퍼 `100/100`, `posts.db`(`id=1438`/`NAVER_REVISED`) 기록 후 대화창 표준 서식 제공(수동 발행 대기).
- **네이버 `tidynote` 3편(옵시디언 가이드) 웹 수동 발행 완료 (`2026-12-09 01:22`)**: `naver_tidynote_03_obsidian_guide.md` H1 제거, `[출처: ...]` 하단(`※ 안내·유의사항` 바로 위) 이동, 도안 1·3·4번(잘림/여백) 재렌더링 → 레드팀(`25835ec3`) `PASSED`, 게이트키퍼 `100/100` 후 수동 발행 완료 (`posts.db` `id=252` `PUBLISHED` / `publishing_logs` `NAVER_MANUAL_PUBLISH` 기록).
- **공공 API 사설 블로그 2종 중장기 로드맵 확정 (`MASTER_PLAN.md` 6장 / `AGENTS.md`)**: ① 국내 API 블로그(`KOSIS`·`ECOS`·`국토부 실거래가` 4대 주제), ② 미국 영어권 API 블로그(`BLS`·`US Census`·`College Scorecard`·`EIA` 4대 주제) — 우선 둘 다 `ideaspot360.com` 사설 도메인 방식으로 기록 확정.
- **네이버 `tidynote` 1·2편 교정·재렌더링 및 수동 교체용 원고 제공 완료**:
  - `tidynote` 1편(`naver_tidynote_01_productivity_tools.md`): H1 제거, `[출처: ...]` 하단(`※ 안내 및 유의사항` 바로 위) 이동, `04_productivity_pitfalls.png` 문구(`나누어 쓰다가`)·수치(`2시간`, `최소 월 1회`) 일치, `## 5. 마치며` 정리 → 레드팀 재감사(`d868b9ff`) `PASSED`, 게이트키퍼 `100/100` 후 대화창 표준 서식 제공(웹 수동 교체 진행).
  - `tidynote` 2편(`naver_tidynote_02_powertoys_guide.md` + `naver_tidynote_02_smarteditor.html`): H1 제거, FancyZones 단축키 `Win + Shift + \`` 교정, `02_powertoys_fancyzones_layout.png`·`02_powertoys_ocr_pin_workflow.png` 여백 겹침 재렌더링, `[출처: ...]` 하단 배치 → 레드팀(`0d0a47b3`) `PASSED`, 게이트키퍼 `100/100`, `copy_naver_post.py tidynote2` & 대화창 표준 서식 제공(웹 수동 교체 진행).
- **네이버 작업 표준 및 히스토리 기록 규칙 강화**: `AGENTS.md`에 출처 하단(`※ 안내·유의사항` 바로 위) 배치, 제목 일반 텍스트+본문 전문 동시 제공, 그리고 **네이버 수동 발행·교체 이력 `CONVERSATION_HISTORY.md` 의무 기록** 규칙 추가.
- **`dev.ideaspot360.com` 내부 링크 개선 푸시 (`e1874bc`)**: `blogs/dev/_layouts/post.html` 및 `style.css`에 `Related Articles`·`Previous/Next Article` 직접 `<a href>` 링크 추가 및 라이브 HTTP 200 반영 확인. (GSC 전수 색인 검사 0/37 미색인 확인 후 홈+핵심 글 1차 요청, 잔여 9개 URL은 12-09 16:05 리마인드 대기)

### 2026-12-06
- **서치 콘솔 1차 색인 요청 완료**: `softwin.tistory.com` 대표 10개(`/183, /179, /170, /161, /152, /143, /133, /125, /116, /107`) Google Search Console 색인 생성 요청 완료 (다음 일정: `12-08` 잔여 색인 요청).
- **블로그 점검 시 자동 동기화 완결**: `check_blog_health.py`에 `blogs/dev` `git pull --ff-only` 자동 실행 반영 및 `AGENTS.md`/`GEMINI.md` 동기화 푸시 의무화 (`12e62cd`, `CRITICAL: 0건`).

### 2026-12-04
- **티스토리 애드센스 거절 대응 정비 완료**: 2024년 구형 글 40편 비공개 및 중복 `/60` 삭제(`sitemap.xml` `119편` 일치), 공지 3종(`/notice/212~214`)·푸터 링크·`<head>` 중복 `<meta>` 제거, GSC 구형 URL 삭제 요청 진행.
- **`dev`·헬스체크·GA4 인프라 보완**: `dev` `/contact.html` 추가(`f9bbf29`), `check_blog_health.py` `ads.txt` 더미 ID(`pub-0000000000000000`) 차단(`b5f1a29`, `d30710e`) 후 `stock`/`markets` `ads.txt` 정상화 확인(`CRITICAL: 0건`), `check_analytics.py` 5개 블로그 `hostName` 분리(`63246b1`) 및 티스토리 GA4 `G-NB1GM4WTG3` 실시간 수집 복구.
- **색인·재신청 일정 확정**: `dev` 10건 색인 요청 완료, **`12-06`/`12-08` 잔여 색인 요청 → `12-18` 중간 점검 → `12-28` 애드센스 재신청** 리마인드를 `AGENTS.md` 및 스케줄러에 등록.

### 2026-11-28
- **티스토리 최우선 16편 전면 보강·감사·반영 완료**: Track 3 단문 4편(`#097, #099, #105, #109`) 및 Track 2 요약형 12편(`#072~#108`)을 영문 `dev` 원문 수준(`7,217~21,993자`)으로 보강 후 독립 레드팀 감사 `[PASSED]` 및 티스토리 웹사이트 16편 전수 재반영(`ok=16, fail=0`, 메인 커밋 `b47fd8e`) 완료.
- **개발 블로그 UI·건강 점검 파이프라인 구축**: `dev.ideaspot360.com` 미승인 `.ad-slot` 빈 박스 숨김(`55c7f9d`) 및 헤더/태그 하단 이동(`caf9a2a`) 적용; 종합 현황·결함 점검 파이프라인(`check_blog_health.py`, `145 passed`) 구축 및 `AGENTS.md`/`GEMINI.md` 연동(`d2aff53`).

### 2026-11-27
- **영구 대화 히스토리 체계 도입**: 모델 변경·대화 압축 시 세부 전제 누락 방지를 위해 `01_you_idea_blog_core/CONVERSATION_HISTORY.md`에 중요 결정·상태 변경만 간략 기록하기로 확정 (`AGENTS.md`/`GEMINI.md` 참조 규칙 연동).
- **애드센스 상태 명확화**: `dev.ideaspot360.com`은 아직 미신청 상태, `softwin.tistory.com`은 수년 전 승인 후 장기 미운영으로 중단된 뒤 근래 재신청 연속 거절을 겪고 보강조치 완료 후 **현재 재신청 심사 중**임을 기록.
- **네이버 서로이웃 판단**: `구글트레이너 류지연` (`awesome_tincher`)은 2023년부터 활동한 실제 AI·구글 교육 전문 블로거로 확인되어 수락 권장 (단, 해당 계정 단독 수락 및 타 계정 동시 품앗이 금지).

### 2026-11-26
- **현황 파악 시 자동 라이브 동기화 의무화**: 사용자가 현황 파악을 지시하면 항상 `python check_live_status.py --sync`를 자동 실행해 라이브와 `data/posts.db`를 동기화한 뒤 보고하도록 `AGENTS.md`/`GEMINI.md`에 영구 반영 (`364afd8`, 8개 블로그 179편 100% 일치 확인).
- **집필 에이전트 `git pull` 지원 및 서브에이전트 통일**: `IroncladGatekeeper` 감사 서브에이전트 `TypeName`을 `research`로 통일하고 메인(`f30ce6b`) 및 코어(`c80b6e1`) 동기화 완료.
- **전 블로그 무결 교정 및 배포 완결**: 티스토리 139편 웹사이트 교체(`68266e1`) 및 개발 블로그 44편 레드팀 3차 승인·배포(`b7ee574`) 완료.
