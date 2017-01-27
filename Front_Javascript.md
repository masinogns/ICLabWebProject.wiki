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
- inline
  ```javascript
<!DOCTYPE html>
<html>
<body>
    <input type="button" onclick="alert('Hello world')" value="Hello world" />
</body>
</html>
```

- script 태그
  ```javascript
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

- 외부 *.js 파일로 분리
  ```javascript
<!DOCTYPE html>
<html>
<body>
    <input type="button" id="hw" value="Hello world" />
    <script type="text/javascript" src="script2.js"></script>
</body>
</html>

var hw = document.getElementById('hw');
hw.addEventListener('click', function(){
    alert('Hello world');
})
```