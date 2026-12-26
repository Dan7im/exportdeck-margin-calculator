# ExportDeck 수출마진 계산기

국내 이커머스 · 해외 수출(아마존·큐텐·쇼피)의 수수료·광고비·물류비·관세까지 반영해 건당 순마진과 BEP ROAS를 계산하는 **단일 HTML 무료 계산기**입니다.
외부 스크립트·폰트·API 없이 `index.html` 하나로 동작하며(오프라인 OK), 입력값은 브라우저 안에서만 계산되고 어디에도 저장·전송되지 않습니다.

- 라이브: https://dan7im.github.io/exportdeck-margin-calculator/
- 샘플 계산 도구 · 실제 요율/관세/환율은 공식 안내로 확인 · 법률/세무/관세 자문 아님

## 파일 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 계산기 본체(단독 동작) + SEO·Open Graph·Twitter Card 메타 + ExportDeck 푸터 |
| `og-cover.png` | 링크 미리보기 이미지 1200×630 |
| `favicon.png` | 파비콘 192×192 |
| `robots.txt` | 검색 로봇 허용 + 사이트맵 위치 |
| `sitemap.xml` | 사이트맵 |
| `.nojekyll` | GitHub Pages의 Jekyll 빌드 건너뛰기 |
| `README.md` | 이 문서 |

## 사이트 주소

`index.html`(canonical · og:url · og:image · twitter:image · JSON-LD), `robots.txt`, `sitemap.xml`의 주소는 `https://dan7im.github.io/exportdeck-margin-calculator/`로 설정되어 있습니다.
저장소 이름이나 계정을 바꾸면 위 파일들의 주소도 함께 바꿔 주세요.

## CTA 링크 스위치 (`EXPORTDECK_LINKS`)

푸터의 Gumroad · Kmong 버튼은 **현재 꺼진 상태**(`show: false`, `data-status="draft-pending"`, "준비 중" 배지, 클릭 불가)입니다.
Gumroad 상품이 아직 Unpublished Draft이고 Kmong 프로필도 공개 전이기 때문입니다.

`index.html` 맨 아래 `<script>` 블록:

```js
var EXPORTDECK_LINKS = {
  show: false,   // ← 승인 후 true 로 바꾸면 버튼이 실제 링크로 활성화됩니다
  urls: {
    gumroad: 'https://exportdeck.gumroad.com/l/export-seller-toolkit',
    'gumroad-store': 'https://exportdeck.gumroad.com',
    kmong: 'https://kmong.com/@엑스포트덱'
  }
};
```

- `show: true` → 각 버튼에 `href` · `target="_blank"` · `rel="noopener noreferrer"`가 붙고 `data-status="live"`로 전환되며 "준비 중" 배지가 사라집니다.
- Gumroad 상품이 Draft인 동안 스토어 링크로만 안내하려면 첫 버튼의 `data-link`를 `gumroad-store`로 바꾸거나 `urls.gumroad` 값을 `https://exportdeck.gumroad.com`으로 바꾸면 됩니다.
- 링크 버튼을 완전히 숨기려면 `<nav class="ed-links" …>` 블록을 지우거나 `display:none`을 주면 됩니다.

## 배포

GitHub Pages — `main` 브랜치 `/` 루트에서 배포합니다. 저장소 **Settings → Pages**에서 Branch `main` / `/(root)`로 설정되어 있습니다.
수정 후 `main`에 push하면 1~2분 안에 반영됩니다.

## 공개 전 체크리스트

- [x] `EXPORTDECK_LINKS.show` 값이 실제 공개 상태와 일치 (Draft면 `false`)
- [ ] 브라우저에서 국내·해외 계산 / 요약 복사 / CSV 다운로드 / 초기화 동작 확인
- [ ] 모바일 1열 레이아웃·다크 모드 확인
- [x] 회사명·대표자명·연락처·거래처명 등 비식별 정보 0건 확인
- [x] `robots.txt` · `sitemap.xml` 주소 확인

## 개인정보·면책

- 입력값은 서버로 전송되지 않으며 어디에도 저장되지 않습니다(브라우저 메모리에서만 계산).
- 결과는 참고용 추정치이며 법률·세무·관세 자문이 아닙니다.
- 모든 예시 수치는 가상 Sample입니다.
