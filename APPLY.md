# 디자인 수정 적용 안내

`leegeonhyeop/ghsqkq`(연습용 복사본)에서 고친 내용을 **실제 사이트 저장소**에 옮기는 방법이에요.
GitHub 웹사이트에서만 해도 되고, 10분이면 끝나요.

## ⭐ 가장 쉬운 방법: 내려받아서 올리기 (5분)

**1. 파일 내려받기**
- 👉 [discover-update.zip 내려받기](https://github.com/leegeonhyeop/ghsqkq/raw/main/apply/discover-update.zip)
- 압축을 풀면 `discover` 폴더 안에 파일 2개가 있어요: `index.html`, `hero-table.webp`

**2. 실제 사이트 저장소에 올리기**
1. GitHub에서 실제 사이트 저장소를 열고 **`discover` 폴더**로 들어가요. (`index.html`, `stores.js`가 있는 폴더)
2. 오른쪽 위 **Add file → Upload files**를 눌러요.
3. 압축 푼 `discover` 폴더 **안의 파일 2개**(`index.html`, `hero-table.webp`)를 끌어다 놓아요.
   - `index.html`은 기존 파일을 **덮어써요.** (그래서 바로 적용돼요)
4. 아래 초록색 **Commit changes**를 눌러요.

**3. 확인하기**
1~2분 뒤 실제 사이트 `/discover/`를 열고 `Ctrl+Shift+R`(맥은 `Cmd+Shift+R`)로 새로고침해요.

> ✅ 2026-12-01에 확인한 결과, 지금 실제 사이트의 `index.html`은 이 수정을 시작한 파일과 **완전히 같아요.**
> 그래서 덮어써도 다른 내용이 사라지지 않아요.
> 단, 그 뒤에 실제 사이트의 `index.html`을 따로 고쳤다면 덮어쓰지 말고 아래 "직접 고치는 방법"을 써 주세요.

---

## 직접 고치는 방법 (파일을 덮어쓰기 싫을 때)

바뀐 건 딱 3가지예요.

| | 무엇을 | 어디서 |
|---|---|---|
| 1 | 문구 한 줄 지우기 | `discover/index.html` |
| 2 | 디자인 코드 붙여 넣기 | `discover/index.html` |
| 3 | 사진 파일 올리기 | `discover` 폴더 |

---

## 1. 문구 한 줄 지우기

1. 실제 사이트 저장소에서 `discover/index.html`을 열어요.
2. 오른쪽 위 **연필(✏️) 버튼**을 눌러요.
3. `Ctrl+F`(맥은 `Cmd+F`)로 `AI 밥친구`를 검색해요.
4. 아래 줄을 **통째로 지워요.**

```html
  <span class="eyebrow"><b>AI 밥친구</b>혼밥 후기로 고른 1인분 식당</span>
```

> 이미 없으면 이 단계는 건너뛰어요.

---

## 2. 디자인 코드 붙여 넣기

같은 편집 화면에서 이어서 해요.

1. `Ctrl+F`로 `</style>`을 검색해요. (처음 나오는 것)
2. `</style>` **바로 윗줄**에 커서를 둬요.
3. 아래 코드 상자의 오른쪽 위 **복사 버튼(📋)**을 눌러 복사하고, `Ctrl+V`로 붙여 넣어요.

```css
/* ---------- 첫 화면 배경: 식탁 사진 (2026-12) ----------
   사진 위에 크림색 막을 덮어 글자가 잘 보이게 한다. 가운데는 진하게, 가장자리는 옅게. 아래쪽은 바탕색으로 이어진다.
   되돌리려면 이 블록만 지우면 된다. */
.hero{background-image:linear-gradient(180deg,rgba(250,247,242,0) 88%,var(--canvas) 100%),radial-gradient(ellipse 50% 40% at 50% 50%,rgba(250,247,242,.93) 0%,rgba(250,247,242,.82) 60%,rgba(250,247,242,.35) 100%),url(hero-table.webp);background-size:cover;background-position:center;padding-bottom:80px}
.hero:before{display:none}
/* 사진 비율(740:579)과 첫 화면 비율을 맞춰 사진 전체가 잘리지 않고 보이게 한다. 내용은 세로 가운데. */
@media (min-width:901px){
  .hero{aspect-ratio:740/579;display:flex;flex-direction:column;justify-content:center;padding-top:40px;padding-bottom:40px}
  .hero>.wrap{width:100%}
}
@media (max-width:900px){
  .hero{background-image:linear-gradient(180deg,rgba(250,247,242,0) 75%,var(--canvas) 100%),linear-gradient(rgba(250,247,242,.84),rgba(250,247,242,.84)),url(hero-table.webp);padding-bottom:48px}
}

/* ---------- 덜 둥근 모서리 (2026-12) ----------
   카드 24px→12px, 썸네일 16px→8px, 태그(알약 모양)→6px. 되돌리려면 이 블록만 지우면 된다. */
:root{--r-xl:12px;--r-lg:8px}
.tag{border-radius:6px}
```

4. 오른쪽 위 초록색 **Commit changes...** → 메시지에 `디자인 수정` → **Commit changes**를 눌러 저장해요.

> 이 코드는 기존 코드를 덮어쓰기만 해요. 마음에 안 들면 이 코드만 지우면 원래대로 돌아가요.

---

## 3. 사진 파일 올리기

1. 사진을 내려받아요: [hero-table.webp](https://github.com/leegeonhyeop/ghsqkq/blob/main/discover/hero-table.webp) → 오른쪽 위 **다운로드(⬇) 버튼**
2. 실제 사이트 저장소에서 **`discover` 폴더**로 들어가요. (`index.html`이 있는 폴더)
3. 오른쪽 위 **Add file → Upload files**를 누르고, 받은 `hero-table.webp`를 끌어다 놓아요.
4. 아래 초록색 **Commit changes**를 눌러요.

> 파일 이름은 꼭 `hero-table.webp` 그대로여야 해요.

---

## 4. 확인하기

1~2분 뒤 실제 사이트의 `/discover/` 페이지를 열고 `Ctrl+Shift+R`(맥은 `Cmd+Shift+R`)로 새로고침해요.

- 첫 화면 뒤에 나무 식탁 음식 사진이 깔려 있고
- 제목·검색창이 가운데에 있고
- 가게 카드와 태그 모서리가 덜 둥글면 성공이에요.

---

## 참고

- **바뀐 내용 전체 비교:** https://github.com/leegeonhyeop/ghsqkq/compare/41bdd28...main
- **파일을 통째로 덮어쓰지 마세요.** 실제 사이트 파일을 그 사이 따로 고쳤을 수 있어서, 위처럼 해당 부분만 옮기는 게 안전해요.
- **사진 사용 권리:** 식탁 사진은 이미지 사이트에서 받은 사진이에요. 실제 사이트에 올리기 전에 사용해도 되는 사진인지(라이선스, 출처 표기) 확인해 주세요.
