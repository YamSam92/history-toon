# 우가뿌가 반도실록 · 한국사 카드툰 뷰어

얌쌤(@yamssam.lab)의 한국사 카드툰 《우가뿌가 반도실록》 감상용 웹 뷰어입니다.

- 감상 주소: <https://yamsam92.github.io/history-toon/>
- 수록: 1화 ~ 61화 (4장 구성 WebP, 총 244장)
- 로그인 없이 누구나 열람 가능합니다.

## 구성

| 경로 | 내용 |
| --- | --- |
| `index.html` | 시대별 목록·필터·정주행·다크모드 뷰어 (단일 파일) |
| `img/epXX.webp` | 1~61화 이미지 (각 화 4장을 세로로 합친 WebP) |
| `.nojekyll` | GitHub Pages가 정적 파일을 그대로 서빙하도록 하는 표시 파일 |

## 갱신 방법

원본 작업 폴더의 `viewer/index.html`과 `viewer/img/`를 이 저장소 루트로 복사한 뒤 커밋·푸시하면
1~2분 안에 사이트에 반영됩니다. 새 화를 추가할 때는 `index.html`의 `EPISODES` 배열에 항목을 더하고
`img/epNN.webp`를 함께 올립니다.
