# Changelog

## v0.2.1 — 2026-12-20

- 타이틀바 브랜드를 본문 여백(28pt)에 정렬 — 숨김 타이틀바에서 신호등 아래로 내려온 브랜드가 78pt 인셋 때문에 본문보다 안쪽에서 시작하던 문제 (#1)
- 내부 구조 리팩터링(동작 변화 없음): 엔진 래퍼를 `EngineEvent`·`EngineLocator`·`EngineProcess`로, 미리듣기/자르기 플레이어를 `Audio/`로, 설정 저장을 `SettingsStore`로 분리
- Debug 엔진 경로를 저장소 폴더명 하드코딩에서 소스 위치 기준으로 변경 — 저장소 이름이 바뀌어도 개발 빌드가 엔진을 찾음
- 문서: `docs/ARCHITECTURE.md` 추가, 경쟁 앱 8종 조사와 기능 후보 Top 8 정리(`docs/research/COMPETITORS_2026-12.md`)
- 계획: v0.3 범위 확정 — ① 완료 알림 + Dock 진행률 ② 동영상 입력(mp4/mov/mkv 등) ③ MP3 320k 출력 + 원본 태그 유지. 상세는 `docs/plans/PLAN_v0.3.md` (구현 미착수)
- 브랜드: GitHub 저장소를 `ethanlee-mac/VocalCut`, 저작권·라이선스를 `© 2026 Ethan Lee`로 통일하고 번들 ID를 `com.ethanlee.vocalcut`로 변경
- 랜딩 페이지 `docs/index.html`(영/한) 추가, `README.md`에 스크린샷·문서·Releases 링크 반영

## v0.2.0 — 2026-12-12

첫 공개 릴리스. 개인용 macOS 앱으로, 소스와 문서를 함께 공개한다.

- Demucs 4.1.0(`htdemucs`) 기반 보컬/반주 분리, 전부 로컬·오프라인
- 자기완결 번들: CPython 3.12, PyTorch, 모델(80 MB), 정적 ffmpeg 6.0
- SwiftUI 4화면(큐 · 결과 · 미리보기 · 설정), warm paper 디자인
- 실제 파형 위 자르기, Fast/Standard/High 프리셋(`--shifts 1/2/4`)
- 보컬·반주 미리듣기 믹서(게인·M/S·원곡 A/B)
- 원본 이름 기반 출력(`원본 (보컬).wav`), 충돌 시 ` (2)`, 하위 폴더 없음
- **보컬만 기본 저장** — 반주 저장은 설정에서 켜는 옵션. v0.1 설정은 자동 마이그레이션
- 다른 맥 재현: `setup-dev.sh`, `fetch-model.sh`(SHA-256 검증), `uv.lock`, `docs/DEV_SETUP.md`
- 커밋 전 리뷰 수정: 전부 실패/취소된 큐가 큐 화면에 고착되던 종료 조건

알려진 제한: ad-hoc 서명(첫 실행 시 우클릭 → 열기), Intel Mac 미지원, Developer ID 공증은 M4.
