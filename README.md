# 눈치맵 (nunchi-map) — 랜딩 / 수요 검증 페이지

목적지만 입력하면 지금 그곳이 얼마나 붐비는지, 얼마나 기다려야 하는지, 현장 분위기까지 한눈에 보여주는 실시간 로컬 혼잡 앱 **눈치맵**의 컨셉 랜딩 페이지입니다.

링크드인 등에 공유해 "이런 니즈가 있는가"를 클릭(관심있어요)으로 측정하는 demand-test 용도의 정적 페이지입니다. 정식 서비스가 아니며 출시를 약속하지 않습니다.

## 구성
- `index.html` — 단일 self-contained 랜딩(외부 CDN/폰트 없음, 라이트/다크, 모바일 우선)
- `assets/app-screenshot.png` — 실제 동작 프로토타입 화면
- `assets/og-banner.png` — 링크드인/OG 카드 이미지 (1200x630), `og-banner.html`에서 렌더

## 배포
GitHub Pages (main 브랜치 루트). 공개 URL: https://hyojunguy.github.io/nunchi-map-landing/

## 관심 카운트
`index.html`의 `COUNTER_BASE`(counterapi.dev)로 '관심있어요' 클릭 수를 집계합니다. 카운터 서비스가 응답하지 않아도 버튼 UX는 정상 동작(감사 상태만 표시)합니다. 필요 시 다른 카운터/애널리틱스로 교체하세요.
