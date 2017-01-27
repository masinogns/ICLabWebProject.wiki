**Tip** 파이썬과 같은 인터프리터 언어라서 코딩 시 ;를 잊는다. ;를 빼먹지 말자!!!

웹 브라우저에서 문서를 볼 수 있도록 작성하는 언어 HTML
HTML로 작성된 문서에 디자인을 입히는 언어 CSS
HTML, CSS로만 작성된 문서는 정지해 있는 문서로만 보인다.

정지 문서에 Javascript를 적용한다면 방문자가 특정 요소에서 동작을 취했을 때 반응하게 할 수 있다.

---

자바스크립트 선언문
자바스크립트 소스 분리(HTML에서 *.js 파일로)

출력 : document.write();
입력 : var string = prompt("input string");

자바스크르립트에 태그를 저장해서 출력시킬 수 있다.
ex) 1행 3열짜리 테이블 만드는 태그
```javascript
var tag = "<_table border='1'>";
tag+="<_tr>";
tag+="<_td>1</td><_td>2</td><_td>3</td>";
tag+="<_/tr>";
tag+="<_/table>";
document.write(tag)
```

확인 취소창 : confirm("message");
확인일 때는 true, 취소일 때는 false를 반환한다.

아이디, 패스워드 logic
alert(); : 경고창
location.reload(); : 새로고침

```javascript
var id = "rlgnsqor";
var pw = "rlgnsqor";

var user_id = prompt("your id?");
var user_pw = prompt("your pw?");

if (id == user_id) {

  if (pw == user_pw) {
    document.write(user_id+", welcome to my homepage");
  }else {
    alert("pw is not correct");
    location.reload();
  }
}else {

  alert("Id is not correct");
  location.reload();
}
```

입력받은 url로 이동

```javascript
var url = prompt();
if(url) location.href = "http://"+url;
```

반복문을 이용한 font color 지정

```javascript
var i = 20;

while (i>=10) {
  if (i%2==0) {
    document.write("<font color='blue'>"+i+"</font>", "<br>");
  }else {
    document.write("<font color='red'>"+i+"</font>", "<br>");
  }

  i--;
}
```

---

## 객체
- 내장 객체 : 브라우저의 자바스크립트 엔진에 내장된 객체
- BOM(browser object model) : 브라우저에 포함된 객체
- DOM(document object model) : html의 모든 요소들을 문서 객체로 선택하여 바꿀 수 있다.


#### 내장 객체

1. 날짜 정보 객체  - 내장 객체 중 유일하게 반드시 생성자 필요.
(어딘가에는 사용할 수 있을 듯 싶다.)

```javascript
var t = new Date()
var nowMonth = t.getMonth()
var nowDate = t.getDate()
var nowDay = t.getDay()

document.write("current Month is "+(nowMonth+1)+"<br>")
document.write("current Date is "+nowDate+"<br>")
document.write("current Day is "+nowDay+"<br>")
```

2. 숫자 객체, 그 중 난수 발생
ex) 0~30까지 정수로 난수를 발생시킨다. 이 때 x에 들어간 값만큼 더한 난수 발생 10~40.

```javascript
var x = 10
document.write(Math.floor(Math.random()*31)+x)
```

**Tip:** 난수로 가위, 바위, 보 게임을 만들 수도 있다.

3. 배열 객체

---
---

생활코딩 JavaScript For Web Browser

HTML에서 JavaScript 로드 방법

- inline : 태그에 연관된 스크립트가 분명하게 드러난다. (단점: 정보와 제어 짬뽕.)
  ```html
<!DOCTYPE html>
<html>
<body>
    <input type="button" onclick="alert('Hello world')" value="Hello world" />
</body>
</html>
```

- script 태그 : HTML 문법이다.
  ```html
<!DOCTYPE html>
<html>
<body>
    <input type="button" id="hw" value="Hello world" />
    <script type="text/javascript">
        var hw = document.getElementById('hw');
        hw.addEventListener('click', function(){
            alert('Hello world');
        })
    </script>
</body>
</html>
```

- 외부 *.js 파일로 분리 : 엄격하게 정보와 제어를 분리
  - 하나의 js파일로 여러 개의 html 파일을 사용할 수 있다.
  - 유지 보수가 용이하다.
  ```html
<!DOCTYPE html>
<html>
<body>
    <input type="button" id="hw" value="Hello world" />
    <script type="text/javascript" src="script2.js"></script>
</body>
</html>
```
  ```javascript
var hw = document.getElementById('hw');
hw.addEventListener('click', function(){
    alert('Hello world');
})
```

- 스크립트 태그 위치에 따라 오류가 날수도 있다.
  ```html
<!DOCTYPE html>
<html>
<head>
// head에 script 태그를 했을 때 웹 브라우저가 스크립트 태그를 먼저 읽기 때문에
// id = hw를 읽기 전이기 때문에 null 오류를 발생시킨다.
// 그러나 window.onload를 사용하게 되면 오류는 발생하지 않는다.
    <script src="script2.js"></script>
</head>
<body>
    <input type="button" id="hw" value="Hello world" />
</body>
</html>
```
```javascript
window.onload = function(){
    var hw = document.getElementById('hw');
    hw.addEventListener('click', function(){
        alert('Hello world');
    })
}
```
window.onload = function()
window.onload는 현재 이 웹페이지에 있는 모든 코드가 다 읽히고 웹 브라우저는 윈도우 객체의 onload라는 메소드를 호출하기로 약속되어있다.

  - 스크립트 태그의 위치에 따른 성능
    - head : *.js를 다운받기 전까지 html 문법 해석을 안한다. 그래서 느리다.
    - body : 모든 html 문법을 해석하고 *.js를 해석하기 때문에 웹페이지가 뜨고 하는것이기 때문에 빠르다.

---

Object Model : 자바스트립트를 이용하여 웹 브라우저를 제어할 수 있게 하는 객체이다.
웹브라우저의 구성요소들은 하나하나가 객체화되어 있다. 
자바스크립트로 이 객체를 제어해서 웹브라우저를 제어할 수 있게 된다. 
이 객체를 Object Model이라고 한다.

객체를 제어하는 방법
웹 브라우저에 랜더링이 끝난 이미지를 변경하려면?
브라우저가 이미 가지고 있는 img 태그에 해당하는 객체를 찾아내야한다.
document.getElementsByTagName : 태그 네임을 이용해서 모든 엘리먼트를 가져온다. 리턴 시 배열을 이용
엘리먼트를 이용해서 img를 동적으로 변경시킬 수 있다.
```javascript
var imgs = document.getElementsBytTagName('img');
imgs[0].style.width='300px'; //이미지의 크기의 폭이 300px만큼 커졌다.
```

widow 객체 : 전역객체, window or frame을 제어하기 위한 객체

DOM : document의 태그들을 제어할 수 있게 한다.
BOM : 브라우저 자체를 제어한다. 현재 이 웹브라우저가 표시하고 있는 페이지 리로드 or 경고창 ...등을 제어할 수 있다.
JavaScriptCore : Object, Array, Function...