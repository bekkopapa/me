# Wiki Log

위키에서 발생한 모든 작업의 로그입니다.

## [2026-04-09] setup | LLM Wiki 환경 구축
- `GEMINI.md` 스키마 정의 및 `raw/`, `wiki/` 구조 생성.
- 초기 인덱스 및 로그 파일 생성.

## [2026-04-09] ingest | Source: llm-wiki.md
- `raw/llm-wiki.md` 원본 복사.
- `wiki/Source-llm-wiki.md` 요약 페이지 생성.

## [2026-04-09] maint | 날씨 기능 제거
- `public/index.html`에서 날씨 표시부(`#weather`) 및 `weather.js` 스크립트 제거.
- `public/JS/weather.js` 파일 삭제.

## [2026-04-09] ui | 타이틀 중앙 정렬 개선
- `public/index.html` 네비게이션 바 레이아웃 수정.
- `flex-1` 및 더미 요소를 활용하여 `sohyunsoo.com` 타이틀을 화면 중앙에 배치.

## [2026-04-09] deploy | 서버 배포 완료
- `npm run build:css` 실행 후 Firebase Hosting 배포 완료.
- 날씨 기능 제거 및 타이틀 중앙 정렬 사항 실제 서버 반영.
- Hosting URL: https://sohyunsoo-2026.web.app

## [2026-04-09] bugfix | 뒤로가기 검은 화면 현상 수정
- `window.onpageshow` 이벤트를 활용하여 브라우저 '뒤로가기' 시 `blackOverlay` 상태 초기화.
- 전환 효과 후 잔치되던 버튼 이미지 상태 복구 로직 추가 (bfcache 대응).

## [2026-04-09] deploy | 버그 수정 사항 배포 완료
- '뒤로가기 검은 화면' 수정 내역 Firebase Hosting 반영 완료.

## [2026-04-09] bugfix | 뒤로가기 현상 3차 대응 (확정)
- 브라우저 캐시 강제 갱신을 위해 `index.html` 내 스크립트 버전 쿼리(`?v=0409`) 적용.
- `resetTransitionState`에 `transition: none`을 추가하여 뒤로가기 시 딜레이 없는 화면 복구 구현.
- `pageshow`, `load`, `DOMContentLoaded` 모든 단계에서 초기화 보장.

## [2026-04-13] maint | 명칭 변경 및 404 오류 수정
- `GameMaker` → `Game Creator`, `AppMaker` → `App Creator`로 명칭 변경 및 관련 파일/코드 업데이트.
- `novel_1`, `novel_2` 페이지 404 오류 해결을 위한 `firebase.json` Rewrite 설정 및 리소스 경로 수정.

## [2026-04-13] deploy | 서버 배포 완료
- Firebase Hosting 배포 완료 (Hosting 전용).
- 소설 페이지 접근성 개선 및 명칭 변경 사항 실서버 반영.



## [2026-11-09] sync | Windows 작업 환경과 Git 동기화 점검
- origin/main과 최신 일치 확인. 기존 wiki/log.md 수정 보존.
- 추적 경로의 Windows 금지 문자·예약 이름·대소문자 충돌 없음. macOS 메타데이터는 로컬 백업 격리 및 로컬 제외 처리.
- 작업 전 백업: `Codex/sync-backups/20261109-180921` (Documents 기준). 자동 커밋·푸시 없음.
