# 갓생 일기장 | WINSOME STUDIO — 웹앱

설치 없이 링크만 열면 쓰는 웹앱 두 개를 GitHub Pages로 올린 저장소입니다.

| 경로 | 앱 | 내용 |
|---|---|---|
| `/` | 랜딩 페이지 | 두 앱으로 이동하는 첫 화면 |
| `/game/` | 1호작 〈작은 생명 지키기〉 | 바키타·틸카요·한국표범 도감 수집 미니게임 (점수 100·300·500 구간마다 실제 이야기 해금) |
| `/hub/` | 2호작 〈윈썸 갓생 허브〉 | 오늘의 철학 한 줄 카드, 퇴근 후 앱테크 체크리스트, 수익 기록 |

- 두 앱 모두 `index.html` 한 파일로 동작합니다(외부 CSS·JS·이미지 의존 없음).
- 기록은 각 방문자의 브라우저 `localStorage`에만 저장되고 서버로 전송되지 않습니다.
- 바로가기: <https://dlsjlb1-cloud.github.io/>

## 고치기

`game/index.html`, `hub/index.html`을 수정해 `main`에 푸시하면 1분 안에 반영됩니다.

```bash
git clone https://github.com/dlsjlb1-cloud/dlsjlb1-cloud.github.io.git
# 파일 수정 후
git commit -am "설명" && git push
```

`preview*.png`는 공유 미리보기(og:image)와 화면 기록용입니다.

---

© 갓생 일기장 | WINSOME STUDIO (@winsome_vlog)
