# 생활기록부 입력 전 점검 (공개판)

고등학교 생활기록부 글을 나이스에 넣기 전에 금지어, 맞춤법, 글자 수, 겹친 글을 확인하는 도구입니다. 2026학년도 기재요령(고등학교)을 기준으로 합니다.

**쓰는 곳: https://huhonduk-glitch.github.io/saenggibu-open/** (설치와 로그인 없음)

- 글을 붙여 넣거나 엑셀, 나이스 PDF를 엽니다.
- 「우리 학교 기준 넣기」에 학교교육계획서, 봉사활동 계획, 임원 명단을 넣으면 임원 재임기간과 학교 봉사까지 점검합니다. PDF, 엑셀, 한글(HWP, HWPX), 사진을 읽습니다.
- 넣은 글과 파일은 컴퓨터 밖으로 나가지 않고 저장되지도 않습니다. 페이지가 바깥과 통신하지 못하게 막아 두었습니다(CSP `connect-src 'none'`).
- 정해 둔 규칙으로 찾는 도구라 놓치는 것이 있습니다. 마지막에는 직접 읽어 보세요.

`index.html`과 `ocr.js`는 비공개 저장소 `saenggibu-check`에서 `node build.mjs`로 만든 결과입니다. 여기서 직접 고치지 않습니다.

## 함께 쓴 것
pdf.js, SheetJS, tesseract.js 7.0.0과 tesseract.js-core 6.1.2, tessdata_fast 한국어 자료(모두 Apache-2.0, `LICENSE-Apache-2.0.txt`). 글꼴은 IBM Plex Sans KR(OFL, `LICENSE-IBMPlexSansKR.txt`).
