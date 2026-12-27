# annuit3-cell.github.io — 강동·하남 · 성동·동대문 소식통 정보 허브

- 공개 주소: https://annuit3-cell.github.io/
- 구성
  - `index.html` — 당근 카페 1·2호 통합 정보 허브 (루트)
  - `seongdong-xi-riverview.html` — 성동자이리버뷰(2027년 2월 입주 예정) 입주·생활 정보 서브페이지 (기존 허브 보존)
  - `sitemap.xml`, `robots.txt`
  - `og-image.png` — 통합 허브 OG 이미지 (1200×630)
  - `og-seongdong-xi-riverview.png` — 서브페이지 OG 이미지 (1200×630)
  - `google2b659a93fb3691fc.html` — Google Search Console HTML 소유권 인증 파일 (루트 유지)

## 당근 카페 링크
- 1호 `강동·하남 소식통|지원금·청약·일자리·맛집` — https://cafe.daangn.com/gangdong-gu-h-1
- 2호 `성동·동대문 소식통|지원금·청약·일자리·맛집` — https://cafe.daangn.com/gangdong-hanam
  (옛 「성동자이리버뷰」 카페 → 새 이름)

`index.html`의 버튼(`#cafe-link-1`, `#cafe-link-2`)과 JSON-LD `sameAs`에 위 두 링크가 들어가 있습니다.
`seongdong-xi-riverview.html`의 `#cafe-link`와 JSON-LD `relatedLink`에는 2호 카페 링크가 들어가 있습니다.
두 페이지 모두 파비콘은 data URI SVG `<link rel="icon">`로 선언되어 있어 `/favicon.ico` 요청이 발생하지 않습니다.
