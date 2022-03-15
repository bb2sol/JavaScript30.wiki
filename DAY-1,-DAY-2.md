# Day 1 **JavaScript Drum Kit**

## `<kbd>` : 키보드 입력 요소

![스크린샷 2022-03-04 오후 8.21.36.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a149c069-92b4-4a39-a84a-925664dee472/스크린샷_2022-03-04_오후_8.21.36.png)

사용자의 입력을 나타내기 위한 폰트

기능?은 없고 단순히 브라우저에서 고정폭 글꼴(글자의 폭이 항상 같은 글꼴)로 표시

## Javascript Event Keycode

[https://keycode.info/](https://keycode.info/)

## `data-*` 데이터 속성

[https://developer.mozilla.org/ko/docs/Learn/HTML/Howto/Use_data_attributes](https://developer.mozilla.org/ko/docs/Learn/HTML/Howto/Use_data_attributes)

HTML 요소에 추가 정보 저장

`data-`로 시작

```jsx
<article
  id="electriccars"
  data-columns="3"
  data-index-number="12314"
  data-parent="cars">
...
</article>
```

### js에서 접근하기

```jsx
const article = document.getElementById('electriccars');

article.dataset.columns; // "3"
article.dataset.indexNumber; // "12314"
**// 주의! 대시는 camelCase로 변환**
article.dataset.parent; // "cars"
```

각 속성은 문자열이고 읽기 및 쓰기 가능
---
# Day 2 **JS and CSS Clock**

## transition-timing-function

[transition-timing-function - CSS: Cascading Style Sheets | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/transition-timing-function)

```jsx
transition-timing-function: cubic-bezier(0.1, 2.7, 0.58, 1);
```

`transition`의 진행 속도를 조절

## Date

[Date - JavaScript | MDN](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Date)

```jsx
const now = new Date();
const sec = now.getSeconds();
const min = now.getMinutes();
const hour = now.getHours();
```

## js에서 css 속성 변경

```jsx
const secondHand = document.querySelector('.second-hand');
secondHand.style.transform = `rotate(${secDegrees}deg)`;
```

이 플젝은 `querySelector`를 이용해서 html 요소를 선택함

## 0도(90도)로 돌아왔을 때 애니메이션이 튀는 문제

다음 시간에 계속...?