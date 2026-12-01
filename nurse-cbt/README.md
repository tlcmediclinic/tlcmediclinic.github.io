# 간호사 국시 CBT — 아이폰 홈 화면 런처

간호사 국가고시 CBT(2027 제67회) 앱을 아이폰 홈 화면에 **전용 아이콘**으로 추가하기 위한 런처 페이지입니다.

- **앱 본체(Apps Script)**: https://script.google.com/macros/s/AKfycbzGXuRczIk3nOCbtB3By0Q3fzZlWJ4sze3ZBpkXSm4iR7hvznRoNm2CNEGM1eR4AUBTWg/exec
- **런처 주소**: https://tlcmediclinic.github.io/nurse-cbt/
- **제작자 표기**: `RN Hoya` (화면에 실명·국문 병원명 없음. 다만 호스팅 주소에 영문 계정명 `tlcmediclinic`이 들어갑니다.)

> **2026-12-01 런처 v2.0 — standalone 해제 (무한 로딩 수정)**
> `apple-mobile-web-app-capable`·`mobile-web-app-capable` 메타와 `manifest.json`의 `display: standalone`을 제거하고 `browser`로 바꿨습니다.
> iOS 홈 화면 아이콘이 standalone 웹뷰로 뜰 때 `script.google.com`으로 이동하면 무한 로딩에 갇혔기 때문입니다. 이제 아이콘을 눌러도 Safari 탭으로 열립니다.
> 이미 추가해 둔 홈 화면 아이콘은 **삭제 후 다시 추가**해야 적용됩니다.

## 이용 코드 기억 (v1.2 앱 / 2026-11-30) · 앱은 v1.3

아이폰 Safari는 Apps Script 앱이 돌아가는 서드파티 iframe의 `localStorage`를 비우기 때문에, 코드를 앱 안에만 저장하면 매번 다시 물었습니다.
그래서 코드를 **1st-party인 이 런처**에 저장합니다.

1. 런처에서 코드를 한 번 넣으면 `?api=check` 확인 후 `localStorage`(`ncbt_launch_v1`)에 저장하고 `…/exec?v=1.2&code=270122`로 넘깁니다.
2. 다음부터는 저장된 코드를 붙여 곧바로 앱으로 이동합니다(코드 화면 없음).
3. 코드 변경은 런처 주소에 **`?reset=1`**. 저장된 코드가 없으면 코드 입력 화면이 뜨고, 코드 없이 앱 주소를 직접 열면 앱이 코드를 묻습니다.

> Apps Script `/exec?c=…` 는 400으로 거부되어 `?code=` 를 씁니다(실측). 서버는 둘 다 읽습니다.

## 디자인

- **네이비·실버 모던 럭셔리** (2026-11-29 교체) — 미드나잇 네이비(`#0B1528` → `#132342`) 풀블리드 배경 + 브러시드 실버 `RN` 모노그램 + `2027` 디테일.
- 과한 3D·반짝이·형광색은 쓰지 않습니다. 런처 페이지도 같은 톤(네이비 배경 + 실버 헤어라인 + 실버 버튼)으로 맞춥니다.
- 아이콘 원본·생성 스크립트: `work/icon_assets/` (`icongen.py`, `preview.py`). 미니멀 힙스터 시안은 `work/icon_assets/B/`.

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 코드 기억·코드 입력 + 아이콘 미리보기 + 아이폰 홈 화면 추가 안내 + [바로 모의고사 시작하기] (네이비·실버 테마) |
| `manifest.json` | PWA 매니페스트(`start_url: ./`, `display: browser`) |
| `icon-180.png` | `apple-touch-icon` (아이폰 홈 화면 아이콘) |
| `icon-192.png` / `icon-512.png` / `icon-1024.png` | 안드로이드·PWA·고해상도용 |

## 동작 규칙 (중요)

1. **저장된 코드가 없으면** 일반 브라우저(Safari 탭)에서 자동 이동하지 않습니다. 안내 카드가 남아 있어야 아이폰이 `apple-touch-icon`을 읽고 `홈 화면에 추가`할 수 있습니다.
2. **저장된 코드가 있으면** 홈 화면 아이콘·일반 브라우저 모두 Safari 탭으로 열려 저장된 코드를 붙여 앱으로 즉시 이동합니다.
3. **`?go=1`** 로 열면 바로 이동합니다. (`manifest.json`의 `start_url`) · **`?reset=1`** 은 저장된 코드를 지웁니다.

> 2026-11-24 `tlcmediclinic.github.io` 루트에서 겪은 문제처럼, 접속 즉시 이동시키면 아이폰이 아이콘을 잡지 못해 기본 회색 아이콘이 됩니다. 이 규칙을 바꾸지 마세요.

## 수정 방법

- 아이콘 교체: 같은 파일명으로 PNG를 덮어쓰고 `index.html`의 `?v=` 없이 그대로 배포하면, 이미 홈 화면에 추가한 사람은 **아이콘을 삭제 후 다시 추가**해야 새 아이콘이 보입니다.
- 앱 주소 변경: `index.html`의 `<script>` 안 `target` 변수와 `.btn`의 `href` 두 곳을 함께 고칩니다.
- 배포: `main` 브랜치에 푸시하면 GitHub Pages에 1분 안에 반영됩니다.
