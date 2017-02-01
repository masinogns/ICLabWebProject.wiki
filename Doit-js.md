내장 객체

날짜 정보 객체 : Date Object
<u>게시판에 글을 쓸 때 일자 부분에 들어갈 수 있다.</u>

```javascript
var t = new Date();

var nowYear = t.getFullYear();
var nowMonth = t.getMonth();
var nowDate = t.getDate();

document.write(nowYear," / ");
document.write(nowMonth+1," / ");
document.write(nowDate);
```

랜덤한 수를 발생시켜 원하는 구간 정수의 값 구하기
Math.fllor(Math.random()*(최댓값-최소값+1))+최소값;

```javascript
var randomNumber = Math.floor(Math.random()*31);

document.write(randomNumber);
```

배열 객체
<u>데이터베이스에서 가져온 데이터들을 넣어 둘 때 이용할 수 있을 것 같다.</u>

문자 객체
<u>데이터베이스에서 가져온 데이터 중에서 특정 문자를 찾기 버튼으로 찾을 때 사용할 수 있다.</u>
<u>이메일을 입력받고 확인하는 작업을 할 때 사용할 수도 있다.</u>
```javascript
var userEmail = prompt("input your email");
var arrUrl = [".co.kr", ".com", ".net", ".or.kr", "go.kr"];

var check1 = false;
var check2 = false;

if (userEmail.indexOf("@")>0) check1 = true;
// indexOf는 찾는 문자가 없을 때만 "-1"을 반환

for (var i = 0; i < arrUrl.length; i++){
  if (userEmail.indexOf(arrUrl[i]>0)) check2 = true;
}

if (check1 && check2){
  document.write(userEmail);
}else {
  alert("It is not email struct");
}
```

정규 표현 객체 : 입력 요소에 데이터를 규칙에 맞게 작성했는지 판단해서 알려주는 객체
1. 내가 지정한 규칙대로 단어가 입력되었는지
2. 잘못된 단어를 포함하고 있는지 찾을 때 사용한다.
<u>이메일을 입력받고 확인하는 작업을 할 때 사용할 수도 있다.</u>
```javascript
// DO It, page 138
var userName = prompt("what your name?");
reg1 = /^[가-힣]{2,5}$/;

while (true) {
  if (reg1.test(userName)) break;

  alert("It is not name struct");
  userName = prompt("retry : what your name?");
}

var userCell = prompt("what your cell phone number?");
reg2 = /^(010|016|011)\d{3,4}\d{4}$/;

while (true) {
  if (reg2.test(userCell)) break;

  alert("It is not cell struct");
  userCell = prompt("retry : what your cell phone number?");
}

var  userEmail = prompt("what your email?");
reg3 = /^\w{5,12}@[a-z]{2,10}[\.][a-z]{2,3}[\.]?[a-z]{0,2}$/;

while (true) {
  if (reg3,test(userEmail)) break;

  alert("It is not email struct");
  userEmail = prompt("retry : what your email?");
}
```

---
---


BOM(browser object model)

window object
<u>경고창, 질의응답 창, 확인/취소 창을 띄울 때 사용할 수 있다.</u>

- alert()
- prompt()
- confirm()

screen object : 사용자 모니터 정보 제공하는 객체
location object : 사용자 브라우저의 주소 창에 url에 대한 정보와 새로고침 기능을 제공하는 객체

history object : 사용자가 방문한 사이트 중 이전에 방문한 사이트와 다음 방문한 사이트로 다시 돌아갈 수 있는 기능을 제공한다.
<u>게시판 글을 쓸 때, 글을 쓰지 않고 목록으로 돌아갈 때 사용할 수 있다.</u>
```javascript
<button id = "prevBtn" onclick = "history.back()">prevButton</button>
```
navigator object : 현재 방문자가 사용하는 브라우저 정보와 운영체제 정보를 제공하는 객체

---
---

DOM(document object model)

선택자
- 직접 선택자 ( id, class, Form Name, Element Name)
- 인접 관계 선택자 ( parentNode, childNodes, firstChild, children, previousSibling, nextSibling)
<u></u>
문서 객체 이벤트 핸들러
<u>메뉴 바에서 마우스를 올려놨을 때 색이 변하게 하는 기능을 구현할 수 있다.</u>
- onclick : 선택한 요소를 마우스로 클릭했을 때
- onmouseover : 선택한 요소에 마우스를 올렸을 때
- onmouseout : 선택한 요소에 마우스가 벗어났을 때
- submit : 선택한 폼에 전송이 일어났을 때

---
---

함수

```javscript
function login(id, pw){
  if(id=="rlgnsqor"){

    if(pw=="rlgnsqor"){
      document.write("wellcome to my website");
    }else {
      alert("It is discorrect pw");
    }
  }else {
    alert("It is discorrect id");
  }
}

var user_id = prompt("input id", "");
var user_pw = prompt("input pw", "");

login(user_id, user_pw);
```

