# E3 · GLOBAL COMMERCE

공식 홈페이지. **단일 HTML + 파비콘 1개, 외부 요청 0** (폰트·이미지·CDN 없음).

| 파일 | 내용 |
|---|---|
| `index.html` | 전체 페이지 (CSS 인라인 · 로고 인라인 SVG · 28KB) |
| `favicon.svg` | 파비콘 (1KB) |

## 수정하는 곳

- **로고**: `index.html` 상단 `<symbol id="mark">`(라이트 배경) / `<symbol id="mark-inv">`(다크 배경) — path만 교체하면 헤더·히어로·푸터에 동시 반영
- **색**: `:root` 의 `--navy` / `--steel` / `--royal` / `--paper`
- **채널 링크**: `#channels` 섹션과 히어로 버튼
- **사업자 정보**: `<footer>`

## 배포

GitHub Pages — `main` 브랜치 루트. 주소 `https://bijko03.github.io/e3/`
