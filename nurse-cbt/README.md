# 간호사 국시 CBT — 아이폰 홈 화면 런처

간호사 국가고시 CBT(2027 제67회) 앱을 아이폰 홈 화면에 **전용 아이콘**으로 추가하기 위한 런처 페이지입니다.

- **앱 본체(Apps Script)**: https://script.google.com/macros/s/AKfycbzGXuRczIk3nOCbtB3By0Q3fzZlWJ4sze3ZBpkXSm4iR7hvznRoNm2CNEGM1eR4AUBTWg/exec
- **런처 주소**: https://tlcmediclinic.github.io/nurse-cbt/
- **제작자 표기**: `RN Hoya` (화면에 실명·국문 병원명 없음. 다만 호스팅 주소에 영문 계정명 `tlcmediclinic`이 들어갑니다.)

## 디자인

- **네이비·실버 모던 럭셔리** (2026-11-29 교체) — 미드나잇 네이비(`#0B1528` → `#132342`) 풀블리드 배경 + 브러시드 실버 `RN` 모노그램 + `2027` 디테일.
- 과한 3D·반짝이·형광색은 쓰지 않습니다. 런처 페이지도 같은 톤(네이비 배경 + 실버 헤어라인 + 실버 버튼)으로 맞춥니다.
- 아이콘 원본·생성 스크립트: `work/icon_assets/` (`icongen.py`, `preview.py`). 미니멀 힙스터 시안은 `work/icon_assets/B/`.

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 아이콘 미리보기 + 아이폰 홈 화면 추가 안내 + [바로 모의고사 시작하기] (네이비·실버 테마) |
| `manifest.json` | PWA 매니페스트(`start_url: ./?go=1`, `display: standalone`) |
| `icon-180.png` | `apple-touch-icon` (아이폰 홈 화면 아이콘) |
| `icon-192.png` / `icon-512.png` / `icon-1024.png` | 안드로이드·PWA·고해상도용 |

## 동작 규칙 (중요)

1. **일반 브라우저(Safari 탭)** 에서는 자동 이동하지 않습니다. 안내 카드가 남아 있어야 아이폰이 `apple-touch-icon`을 읽고 `홈 화면에 추가`할 수 있습니다.
2. **홈 화면 아이콘(standalone)** 으로 열렸을 때만 앱 URL로 즉시 이동합니다.
   - iOS: `navigator.standalone === true`
   - Android/PWA: `matchMedia('(display-mode: standalone)')`
3. **`?go=1`** 로 열면 바로 이동합니다. (`manifest.json`의 `start_url`)

> 2026-11-24 `tlcmediclinic.github.io` 루트에서 겪은 문제처럼, 접속 즉시 이동시키면 아이폰이 아이콘을 잡지 못해 기본 회색 아이콘이 됩니다. 이 규칙을 바꾸지 마세요.

## 수정 방법

- 아이콘 교체: 같은 파일명으로 PNG를 덮어쓰고 `index.html`의 `?v=` 없이 그대로 배포하면, 이미 홈 화면에 추가한 사람은 **아이콘을 삭제 후 다시 추가**해야 새 아이콘이 보입니다.
- 앱 주소 변경: `index.html`의 `<script>` 안 `target` 변수와 `.btn`의 `href` 두 곳을 함께 고칩니다.
- 배포: `main` 브랜치에 푸시하면 GitHub Pages에 1분 안에 반영됩니다.
