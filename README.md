# 통합회원 신규가입 혜택 안내 페이지 (QR 랜딩)

매장 홍보물 QR로 접속하는 모바일 안내페이지입니다.

- 혜택1 카드 → 본오더 통합회원 가입페이지
- 혜택2 카드 → 네이버폼 영수증 등록페이지

## 페이지 주소 (브랜드별 QR)

| 브랜드 | 파일 | 주소 |
|---|---|---|
| 본우리반상 | `woori/index.html` | https://bonevent.github.io/bon-qr-event/woori/ |
| 본가네국밥 · 본설렁탕 | `gukbap/index.html` | https://bonevent.github.io/bon-qr-event/gukbap/ |
| 공통(초기 버전) | `index.html` | https://bonevent.github.io/bon-qr-event/ |

혜택1 예시 화면 이미지는 `img/` 폴더에 있습니다.

## 링크 바꾸는 법

각 페이지 파일(`woori/index.html`, `gukbap/index.html`) 맨 아래 `LINKS` 부분의 주소만 바꾸면 됩니다. 두 브랜드 페이지는 따로 되어 있으니 각각 수정해 주세요.

```js
var LINKS = {
  benefit1: "본오더 가입페이지 주소",
  benefit2: "네이버폼 주소"
};
```

GitHub 웹에서 해당 파일 → 연필(Edit) 아이콘 → 주소 수정 → Commit changes.
1~2분 뒤 사이트에 반영되며, 사이트 주소(QR)는 바뀌지 않습니다.
