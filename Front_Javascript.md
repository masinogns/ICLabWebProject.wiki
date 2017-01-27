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

---
---

## BOM = Browser Object Model 
- 브라우저가 제공해주는 객체들
- 자바스크립트를 통해서 객체를 제어할 수 있다.
- ex)  현재 동작중인 웹 브라우저 버전 명, 현재 웹에서 다른 url로 이동하거나

---

#### 전역 객체 Window

앞에 하나는 윈도우 객체가 없고 다른 하는  있다.
없을 때는 암시적으로 window가 생략된 것이다.

alert('hello world');
window.alert('hello world');

즉, 윈도우 객체는 모든 객체, 함수를 포함한다.
구성은 DOM, BOM, javascript 내장 객체들이 포함된다.


#### 사용자와 커뮤니케이션 하기
HTML은 form을 통해서 사용자와 커뮤니케이션 할 수 있는 기능을 제공한다.
자바스크립트에는 사용자와 정보를 주고 받을 수 있는 간편한 수단을 제공한다.

- alert 
  - 경고창이라고 부른다. 
  - 사용자에게 정보를 제공하는 용도로 많이 사용한다.
  - 경고창에 확인을 누르기 전에는 다음에 로직이 실행이 되지 않고 멈춘다.

- confirm
  - 확인을 누르면 true, 취소를 누르면 false를 반환한다.
  - 조건문을 함께 이용해서 사용하여 쓴다.
  ```javascript
if(confirm('Ok')){
    alert('ok');
}else{
    alert('cancel');
}
```

- prompt
  - 웹 브라우저 사용 시 입력 창을 만든다.
  - 사용자로부터 입력을 받는 기능
  ```javascript
if(prompt('id?')==='rlgnsqor'){
    alert('welcome');
}else{
    alert('fail');
}
```

---

#### Location 객체

Location 객체는 현재 브라우저 창의 문서의 URL을 알려주는 객체이다.
이 객체를 이용해서 윈도우의 문서 url을 변경할 수 있고 문서의 위치와 관련해서 다양한 정보를 얻을 수 있다.

문서의 주소 정보

- 현재 윈도우의 URL 알아내는 2가지 방법
```javascript 
console.log(location.toString(), location.href);
```

문서의 주소 변경

- 현재 웹 페이지에서 다른 웹 페이지로 문서 이동
```javascript
location.href = 'http://egoing.net';
location.href = 'http://www.naver.com';
```

- 현재 웹 페이지 새로고침
```javascript
location.reload();
```

---

#### Navigatior 객체

브라우저의 정보를 제공하는 객체다.
주로 호환성 문제등을 위해서 사용한다.

- 크로스 브라우징이란? (일단 자료만 모음. 정리 필요)
브라우저마다 다르게 동작한다. 
웹 페이지를 만들고 나면, 그 웹 페이지가 모든 브라우저에서 깨지지 않고 의도한 대로 올바르게 나오길 원합니다. 
다양한 브라우저에서 동일한 Interface를 유지하게 만드는 Web Publishing 이라고 말할 수 있습니다.

- Navigator 객체
```javascript
console.dir(navigator);
```
  - appName
  - appVersion : 웹 브라우저 버전
  - userAgent : 브라우저가 서버측으로 전송하는 USER-AGENT HTTP 헤더의 내용이다. (appVersion과 비슷하다.)
  - platform : 브라우저가 동작하고 있는 운영체제에 대한 정보다.

- 기능 테스트
Navigator 객체를 이용해서 브라우저 호환성을 위해서 주로 사용한다.
기능 테스트를 이용해서 크로스 브라우징 이슈로부터 자유로워질 수 있다.

즉, Navigator 객체는 크로스 브라우징과 관련되어 있고 이 크로스 브라우징 문제를 해결할 수 있는 객체인 것 같다.

---

#### 창 제어

자바스크립트를 이용해서 새로운 창을 열고 닫는 방법, 창과 창 사이에 커뮤니케이션 하는 방법

- 창 제어
  - window.open : 옵션이 있음을 인지하라.
```javascript
window.open('*.html'); // 새로운 창을 연다.
window.open('*.html', '_self'); // 자기 자신의 창에서
window.open('*.html', '_blank'); // 새로운 창을 연다.
```
  - window.close();

- 상호작용 : 서버가 구축되어있는 환경에서만 할 수 있다. 같은 도메인인 경우에만 할 수 있다.
  - 핵심 : win = window.open('demo2.html', 'ot'); 에서 win가 window 객체를 가르키고 있다.
  - window 객체를 가르키고 있는 win으로 열린 새로운 창에 대한 제어를 할 수 있다.

- 보안

---
---

## DOM

#### 제어 대상 찾기 ( DOM )
DOM을 통해 문서를 제어하기 위해서 하는 가장 첫 번째 하는 일
제어 대상에 해당되는 객체 찾기.
HTML 문서는 태그로 이루어져 있고 브라우저는 이 문서를 해석할 때 각 태그를 읽어들이면서 태그 객체를 만들어 놓는다.
우리는 브라우저가 만들어 놓은 태그를 찾는 방법을 먼저 익혀야 한다.

문서 내에서 객체 찾는 방법
- 엘리먼트는 태그의 다른 이름이다.
- 1. document.getElementsByTagName
- li 태그 찾기
  - var lis = document.getElementsByTagName('li');

```javascript
<!DOCTYPE html>
<html>
<body>
<ul>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ul>
<script>
    var lis = document.getElementsByTagName('li');
    for(var i=0; i < lis.length; i++){
        lis[i].style.color='red';   
    }
</script>
</body>
</html>
```
- ul태그 안에 li 태그 찾기
  - var ul = document.getElementsByTagName('ul')[0];
  - var lis = ul.getElementsByTagName('li');

```javascript
<!DOCTYPE html>
<html>
<body>
<ul>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ul>
<ol>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ol>
<script>
    var ul = document.getElementsByTagName('ul')[0];
    var lis = ul.getElementsByTagName('li');
    for(var i=0; lis.length; i++){
        lis[i].style.color='red';   
    }
</script>
</body>
</html>
```
  
- 2. class 속성의 값을 기준으로 객체를 조회
  - <li class="active">JavaScript</li>
  - var lis = document.getElementsByClassName('active');

```javascript
<!DOCTYPE html>
<html>
<body>
<ul>
    <li>HTML</li>
    <li class="active">CSS</li>
    <li class="active">JavaScript</li>
</ul>
<script>
    var lis = document.getElementsByClassName('active');
    for(var i=0; i < lis.length; i++){
        lis[i].style.color='red';   
    }
</script>
</body>
</html>
```

- 3. d 값을 기준으로 객체를 조회. 하나의 결과만을 반환한다. 가장 성능이 좋다.
  - 하나의 엘리먼트만을 조회한다. id는 유일무이한 식별자이기 때문이다.
  - <li id="active">CSS</li>
  - var li = document.getElementById('active');

```javascript
<!DOCTYPE html>
<html>
<body>
<ul>
    <li>HTML</li>
    <li id="active">CSS</li>
    <li>JavaScript</li>
</ul>
<script>
    var li = document.getElementById('active');
    li.style.color='red';
</script>
</body>
</html>
```

- 4. css 선택자의 문법을 이용해서 객체를 조회
  - querySelector : 하나의 것, 첫번째 것 만 조회
  - querySelectorAll : 모든 것 조회

```javascript
<!DOCTYPE html>
<html>
<body>
<ul>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ul>
<ol>
    <li class="active">HTML</li>
    <li class="active">CSS</li>
    <li>JavaScript</li>
</ol>

<script>
    var li = document.querySelector('li');
    li.style.color='red';

    var lis = document.querySelectorAll('.active');
    for(var name in lis){
        lis[name].style.color = 'blue';
    }
</script>
</body>
</html>

```

---

#### Jquery

라이브러리 : 자주 사용하는 로직을 재사용할 수 있도록 고안된 소프트웨어
DOM을 이용하면 10줄이 되는 것을 라이브러리를 이용하면 1, 2줄
즉, 같은 일을 훨씬 적은 수로 가독성이나 유지보수를 향상시킬 수 있다.

기본 사용법
- CDN을 이용한 소스로 jqery 로딩.
  - <script src="https://code.jquery.com/jquery-2.2.1.js"></script>
- 기본 jqery 작성
  - $('body').prepend('<h1>Hello world</h1>');
    - $('body') : body 태그를 선택해라.
    - .prepend(~~); : body 태그 뒤에 prepend한 것을 끼워넣어라.

---

#### Jquery로 제어 대상 찾기



