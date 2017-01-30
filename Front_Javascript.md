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

jQuery의 기본 문법은 단순하고 강력하다.

**$('li').css('color', 'red');**
- $ : jQuery function
- $('#') : #에 Css 선택자가 들어온다. 조회하려고 하는 엘리먼트들을 선택할 수 있는 선택자
- $('#'). : .은 jQuery function에서 리턴된 결과가 jQuery 객체이다.
- $('#').css : jQuery 객체에 css method를 실행하는 결과가 나온다.

jQuery와 DOM의 차이점을 보여주는 소스코드. 실행해보길 바람. 출처 : 생활코딩

DOM이 jQuery에서의 변함
- li 태그 --> $('li') : 태그명
- class 선택자 --> $('.active') : 클래스명
- id 선택자 --> $('$active') : id명

```html
<!DOCTYPE html>
<html>
<head>
    <style>
    #demo{width:200px;float: left; margin-top:120px;}
    #execute{float: left; margin:0; font-size:0.9em;}
    #execute{padding-left: 5px}
    #execute li{list-style: none}
    #execute pre{border:1px solid gray; padding:10px;}
    </style>
</head>
<body>
<ul id="demo">
    <li class="active">HTML</li>
    <li id="active">CSS</li>
    <li class="active">JavaScript</li>
</ul>
<ul id="execute">
    <li>
        <pre>
var lis = document.getElementsByTagName('li');
for(var i=0; i&lt;lis.length; i++){
    lis[i].style.color='red';   
</pre>
        <pre>
$('li').css('color', 'red')     </pre>
        <input type="button" value="execute" onclick="$('li').css('color', 'red')" />
    </li>
    <li>
        <pre>
var lis = document.getElementsByClassName('active');
for(var i=0; i &lt; lis.length; i++){
    lis[i].style.color='red';   
}</pre>
        <pre>
$('.active').css('color', 'red')</pre>
        <input type="button" value="execute" onclick="$('.active').css('color', 'red')" />
    </li>
    <li>
        <pre>
var li = document.getElementById('active');
li.style.color='red';
li.style.textDecoration='underline';</pre>
        <pre>
$('$active').css('color', 'red').css('textDecoration', 'underline');
        </pre>
        <input type="button" value="execute" onclick="$('#active').css('color', 'red').css('textDecoration', 'underline')" />
    </li>
</ul>
<script src="//code.jquery.com/jquery-1.11.0.min.js"></script>
</body>
</html>
```

---

#### HTMLElement

document.getElementById : 리턴 데이터 타입은 HTMLLIELement
document.getElementsByTagName : 리턴 데이터 타입은 HTMLCollection
즉 실행결과가 하나인 경우 HTMLLIELement, 복수인 경우 HTMLCollection을 리턴하고 있다. 

DOM 트리 (한 번 찾아서 보아야 할 듯)
모든 엘리먼트는 HTMLElement의 자식이다. 따라서 HTMLElement의 프로퍼티를 똑같이 가지고 있다. 
동시에 엘리먼트의 성격에 따라서 자신만의 프로퍼티를 가지고 있는데 이것은 엘리먼트의 성격에 따라서 달라진다. 
HTMLElement는 Element의 자식이고 Element는 Node의 자식이다. Node는 Object의 자식이다. 
이러한 관계를 DOM Tree라고 한다.
이러한 관계를 이해하지 못하면 필요한 API를 찾아내는 것이 어렵거나 몹시 혼란스러울 것이다. 
다행인 것은 jQuery와 같은 라이브러리를 이용한다면 이러한 관계를 몰라도 된다. 
혹시 이해가 안된다고 너무 상심하지 말자.

#### HTMLCollection

HTMLCollection은 리턴 결과가 복수인 경우에 사용하게 되는 객체다. 
유사배열로 배열과 비슷한 사용방법을 가지고 있지만 배열은 아니다. 

---

#### jQuery 객체

jQuery 객체는 jQuery 함수를 리턴한 결과 값을 이용해서 선택한 엘리먼트들에 대해서 처리할 작업을 프로퍼티로 가지고 있는 객체다.
예를 들어 설명하자면, var li = $('li');
- var li 이 부분에 jQuery 함수가 리턴한 객체가 담긴다.
- $('#') 이 모양이 jQuery 함수이다.

li.css('text-decoration', 'underline'); : 어떤 옵션 값을 설정하기
li.css('text-decoration'); : 가져오기 .(. 이게 무슨 말인지는 모르겠다.)
li.css('text-decoration', 'underline').css('color', 'red'); : chaing

조회 결과

한가지 주의할 것은 li[i]의 값은 해당 엘리먼트에 대한 jQuery 객체가 아니라 DOM 객체라는 것이다. 따라서 jQuery의 기능을 이용해서 이 객체를 제어하려면 jQuery 함수를 이용해야 한다. 

```html
<ul>
    <li>html</li>
    <li>css</li>
    <li>JavaScript</li>
</ul>
<script src="http://code.jquery.com/jquery-1.11.0.min.js"></script>
<script>
    console.log($('li').length);
    console.log($('li')[0]);
    var li = $('li');
    for(var i=0; i<li.length; i++){
        console.log(li[i]);
    }
</script>
```
이 소스에서  console.log(li[i]); 이 부분을 주의해야 한다.
위의 주의 부분을 $(li[i]).css('color', 'red'); 이렇게 바꾸어줘야 한다.
li[0].constructor 의 결과를 보면 HTMLLiElement라고 DOM 객체(Element 객체)로 반환된다.
DOM 객체를 jQuery 객체로 바꾸어 주어야 하고 바꾸는 방법은 위와 같다.

.map()

jQuery 객체 API

---

## HTMLLIElement

Element
- | HTMLElement
  - | HTMLLIElement
- | XMLElemnt
- | SVGElement ...

Element와 HTMLElement를 구분하나?
DOM은 HTML만을 위한 것이 아니라 마크업 언어를 제어하기위한 규격이 DOM이기 때문에
DOM 표준은 HTML, XML, SVG, XUL ... 많은 마크업 언어를 프로그래밍적으로 제어하기 위한 표준이기 때문에
그 각각의 언어들은 엘리먼트들을 가지고있고 엘리먼트를 가지고 제어할 수 잇는 기능들이 정의되어있다.
HTMLElement는 HTML이라는 특정한 언어가 가져야할 기능들을 정의해 놓은 것이다.
대표적인 것이 style이다.

주요기능

- 식별자
문서내에서 특정한 엘리먼트를 식별하기 위한 용도로 사용되는 API

- Element.classList
- Element.className
- Element.id
- Element.tagName

조회
엘리먼트의 하위 엘리먼트를 조회하는 API

- Element.getElementsByClassName
- Element.getElementsByTagName
- Element.querySelector
- Element.querySelectorAll

속성
엘리먼트의 속성을 알아내고 변경하는 API

- Element.getAttribute(name)
- Element.setAttribute(name, value)
- Element.hasAttribute(name);
- Element.removeAttribute(name);


jQuery 속성 제어 API
jQuery는 적은 코드로 같은 기능을 하기 위한 목표, 격식보다는 실용성을 추구함.

jQuery에서는 Element API의 HTMLElement를 하는 기능들을 어떻게 제어하는가를 알아본다.
jQuery 객체의 메소드 중 setAttribute, getAttribute에 대응되는 메소드는 attr이다. 
또한 removeAttribute에 대응되는 메소드로는 removeAttr이 있다. 

DOM과 마찬가지로 jQuery도 속성(attribute)과 프로퍼티를 구분한다. 속성은 attr, 프로퍼티는 prop 메소드를 사용한다.
```javascript
<a id="t1" href="./demo.html">opentutorials</a>

<script>
var t1 = $('#t1');
console.log(t1.attr('href')); // ./demo.html
console.log(t1.prop('href')); // http://localhost/jQuert~~~/demo.html
```

jQuery를 이용하면 프로퍼티의 이름으로 어떤 것을 사용하건 올바른 것으로 교정해준다. 
set, get 이렇게 나뉘어 지지않고 하나로 통합되어있다.
이런 것이 라이브러리를 사용하는 의의라고 할수 있겠다.

jQuery 조회 범위 제한
```javascript
<li class = "marked">
<li id= "active">
  <ul>
    <li class="marked"> eee
...

$(".marked", "#active").css("background_color", "red");
$("#active .marked").css("background_color", "red");
$('#active').css('color','blue').find('.marked').css( "background-color", "red" );
```
find가 속해있는 $('#active')에서 marked를 찾는 것이다.

---

## 노드 객체

주요기능
Node 객체의 주요한 임무는 아래와 같다.

관계
엘리먼트는 서로 부모, 자식, 혹은 형제자매 관계로 연결되어 있다. 각각의 Node가 다른 Node와 연결된 정보를 보여주는 API를 통해서 문서를 프로그래밍적으로 탐색할 수 있다.

- Node.childNodes
- Node.firstChild
- Node.lastChild
- Node.nextSibling
- Node.previousSibling
- Node.contains()
- Node.hasChildNodes()

노드의 종류
Node 객체는 모든 구성요소를 대표하는 객체이기 때문에 각각의 구성요소가 어떤 카테고리에 속하는 것인지를 알려주는 식별자를 제공한다. 

- Node.nodeType
- Node.nodeName

값
Node 객체의 값을 제공하는 API

- Node.nodeValue
- Node.textContent

자식관리
Node 객체의 자식을 추가하는 방법에 대한 API

- Node.appendChild()
- Node.removeChild()

---

## 이벤트

#### 이벤트 정의

이벤트(event)는 어떤 사건을 의미한다. 
브라우저에서의 사건이란 사용자가 클릭을 했을 '때', 스크롤을 했을 '때', 필드의 내용을 바꾸었을 '때'와 같은 것을 의미한다. 

event target : target은 이벤트가 일어날 객체를 의미한다. 
event handle : 이벤트가 발생했을 때 동작하는 코드를 의미한다.

버튼을 클릭했을 때 어떤 행위를 한다면, 
여기서 이벤트 타겟은 <u>버튼</u>이다. type = "button" 
이벤트 핸들(이벤트 함수)은 클릭했을 때 행위를 말한다. onclick = "alert(window.location)"

```html
<input type="button" onclick="alert(window.location)" value="alert(window.href)" />
```


#### 이벤트 등록 방법

이벤트 프로그래밍을 하기 위해서는 이벤트의 대상에 이벤트 핸들러를 등록해줘야 한다. 

- 인라인 방식
인라인 방식은 이벤트를 이벤트 대상의 <u>태그 속성으로 지정</u>하는 것이다. 
다음은 버튼을 클릭했을 때 Hello world를 경고창으로 출력한다.
```html
<input type="button" onclick="alert(window.location)" value="alert(window.href)" />
```

- 프로퍼티 리스너
프로퍼티 리스너 방식은 이벤트 대상에 해당하는 <u>객체의 프로퍼티로 이벤트를 등록</u>하는 방식이다. 
html과 javascript 분리 가능
하는 방법 : 객체를 찾고 그 객체가 눌렸을 때, 함수를 지정해서 어떤 동작을 하게될지 지정해주는 방식이다.
이벤트 타깃으로 어떤 버튼에서 이벤트가 발생했는지 알 수 있다.
```html
<body>
    <input type="button" id="target" value="button" />
<script>
    var t = document.getElementById('target');
    t.onclick = function(event){
        alert('Hello world, '+event.target.value)
    }
</script>
```

- addEventListener() : 이거 강추
하나의 객체에 여러 개의 이벤트 핸들러를 등록할 수 있다.
```html
<input type="button" id="target" value="button" />
<script>
    var t = document.getElementById('target');
// 이벤트 속성이 'click'일 때, function()을 호출하여 실행해라.
    t.addEventListener('click', function(event){
        alert('Hello world, '+event.target.value);
    });
</script>
```

```html
<input type="button" id="target" value="button" />
<script>
    var t = document.getElementById('target');
    t.addEventListener('click', function(event){
        alert(1);
    });
    t.addEventListener('click', function(event){
        alert(2);
    });
</script>
```

```html
<input type="button" id="target1" value="button1" />
<input type="button" id="target2" value="button2" />
<script>
    var t1 = document.getElementById('target1');
    var t2 = document.getElementById('target2');
    function btn_listener(event){
        switch(event.target.id){
            case 'target1':
                alert(1);
                break;
            case 'target2':
                alert(2);
                break;
        }
    }
    t1.addEventListener('click', btn_listener);
    t2.addEventListener('click', btn_listener);
</script>
```

#### 이벤트 전파

교통 정리
html<body<fieldset<input ~~~>>>> 만약 input 버튼의 핸들러만 눌렀을 뿐인데.
모든 태그에 이벤트가 장착되어 있다면, 교통 정리가 필요할 것이다.
교통 정리 해주는 것이 '캡처링'과 '버블링'이 있다.
캡처링은 html 태그 이벤트부터 input 버튼 이벤트까지 가는 것이고
버블링은 input 버튼부터 이벤트가 일어나 html 이벤트가지 가는 것이다.

```html
// true일 때, 캡처링이고, false일 때, 버블링으로 이벤트 전파 방식이 적용된다.
document.getElementById('target').addEventListener('click', handler, true);
document.getElementById('target').addEventListener('click', handler, false);
```

#### 이벤트 적용 js vs jQuery

```html
<input type="button" id="pure" value="pure" />
<input type="button" id="jquery" value="jQuery" />
<script src="//code.jquery.com/jquery-1.11.0.min.js"></script>
<script>
    // 순수하게 구현했을 때
    var target = document.getElementById('pure');
    if(target.addEventListener){
        target.addEventListener('click', function(event){
            alert('pure');
        });
    } else {
        target.attachEvent('onclick', function(event){
            alert('pure');
        });
    }
 
    // jQuery를 사용했을 때
    $('#jquery').on('click', function(event){
        alert('jQuery');
    })
</script>
```