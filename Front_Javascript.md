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

