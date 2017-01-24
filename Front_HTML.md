## 개요

- 기본 문법
- 표
- 입력 양식
- 정보로서의 HTML
- HTML5

---

> HTML 
> HyperText : 링크라고 하는 기능이 하이퍼 텍스트이고 하이퍼텍스트를 가장 중요한 특징으로 하는
> Markup : 마크업이라는 문법적인 형식, 특성을 가지고 있는
> Language : 컴퓨터 프로그래밍 언어

Language : 약속을 공유하고 있기 때문에 서로(인간과 인간, 인간과 기계, 인간과 컴퓨터)가 소통을 할 수 있다.
이 때, 인간과 웹 브라우저 사이의 약속(언어)를 "HTML"이라고 한다.
인간이 HTML언어로 웹 페이지를 작성해서 웹 브라우저에게 건내주면 웹 브라우저는 HTML을 하나 하나 해석해가며 해석한 것을 띄워준다.

## 기본 문법 a.html

태그 : 가장 중요한 특징
<strong>자신의 힘</strong> : strong이라는 태그는 뒤에 문장을 진하게 하라는 약속이 되어있다.
<string> : 시작 태그, </strong> : 닫히는 태그

#### 하이퍼텍스트와 속성 a.html

속성 : href, target 속성에 이름에 따라 기능이 약속되어 있다.
a (anchor) 태그의 속성 2개 
- href : url을 넣어주어 눌렀을 때 해당 url로 이동
- target : 빈 창에 새로 만들지, 해당 창에서 이동할지

#### 태그의 중첩과 목록 b.html

태그들을 중첩해서 사용하는 경우
li(list) 태그 : 각 각의 항목들을 리스트로 표현하기 위해 사용
li 태그는 단독으로 사용되지 않는다. 성격이 다른 두개의 리스트를 나누어 주어야 한다. 하지만 브라우저는 줄바꿈을 무시한다.
그래서 성격이 같은 항목들을 어떤 태그(ui or ol)로 각 각 묶어준어 그룹핑을 해준다.

ul(unordered list) 태그 : 숫자가 붙지 않는 리스트로 표현.
ol(ordered list) 태그 : 숫자가 붙는 리스트로 표현.

태그 중첩의 이유

#### 문서의 구조

head : 문서의 본문의 해당되는 정보는 아니지만 문서의 부가적인 정보를 담고있다. (제목, 문자 형태 ...)
body : 문서의 본문의 해당되는 정보

#### DOCTYPE

<!DOCTYPE html>
DOCTYPE : Document type declaration 문서 형식 선언
내가 작성한 HTML 코드가 어떤 방식의 표준의 HTML 코드로 작성되었는지 알려주는 정보이다.

#### 웹사이트 만들기 index.html 1~4.html

페이지 소스를 보면서 태그와 속성을 보고 알 수 있고 검색을 하면서 찾아서 지식화시킬 수 있다.
웹 페이지를 만들 수 있다.
html 인클루드를 한 번 찾아보자.

#### 개발도구

- atom ( 추천 확장기능 emmet )
- sublime text ( 추천 확장기능 emmet )
- bracket

#### 변천사와 통계

통계에서 태그들의 빈도수에 따라 20개의 가장 많이 사용되는 빈도의 태그를 소개한다. 볼 만하다.
[통계](https://developers.google.com/webmasters/state-of-the-web/)

#### 단락 : p 태그

pharagraph(단락)
단락 표현 방법 : 줄바꿈과 여백을 넣는 것
단락 사이 공백을 더 넣는 방법 2가지
- br 태그를 이용 : 줄바꿈 여러 개 가능
- p 태그를 이용 : 기본 여백을 css를 통해서 여백을 더 떨어트릴 수 있다.

#### 줄바꿈 : br

줄바꿈을 할 때 p태그를 써도 되지만, p태그는 줄바꿈 간격이 고정되어있다.
br태그를 이용해서 자유롭게 간격을 변형시킬 수 있다.
br태그는 닫히는 태그가 없고 열리는 태그만 있다.
br태그를 여러 번 사용함으로써 줄바꿈 간격을 자유롭게 할 수 있다.

p태그와 br태그의 차이
p태그는 단락이라는 정보를 제공하고 줄을 바꿔준다.
br태그는 어떠한 정보도 제공하지는 않지만 자유롭게 줄바꿈을 할 수 있다.


#### 이미지 : img

태그 : img
속성
- src : 이미지 파일의 이름
- alt : 이미지가 없거나 깨졌을 때, alt(alternative text)를 표시한다.
- title : 마우스를 이미지에 올려놓았을 때 나오는 string
- width : 폭, 픽셀 크기만큼 이미지 사이즈를 정한다.
- height : 높이


---

## 표 만들기 table.html

#### 기본

td태그 : table data로, 표의 각각의 데이터들을 의미한다.
tr태그 : table row의 약자로, 하나의 행이 되고, 밑에 행으로 보내고. 즉 같은 행에 속하는 것들을 그룹핑해주어야 한다.
table태그 : 전체적으로 table태그로 묶어주어야 테이블이 만들어진다. (td태그와 tr태그를 포함)

테이블 테두리 정하는 방법
- html을 이용할 때, table태그 속성 boarder 이용
- css 를 이용하여 테이블 꾸미기

레이아웃 잡기
- 얫날에는 table로도 레이아웃을 짰다. but table은 구조화된 데이터를 표현할 때 사용하는 것이다.
- css를 통해서 레이아웃을 만들어라. 하며 수단을 제공


#### 구조

성격이 다른 두개의 행을 태그를 이용해서 구분지어주는 방법
시각적으로는 차이가 없다.
태그는 정보를 정의하는 역할을 하는 놈이다.
그렇기때문에 웹 페이지에 담겨있는 정보를 가치있게하려면 잘 구조화하고 잘 표현해야한다. 태그를 이용해서.

thead : table head태그를 이용해서 테이블의 헤드부분을 정의해준다.
tbody : table body태그를 이용해서 테이블의 바디부분을 정의해준다.
th : table header data로써 테이블 행의 제목을 표현한다. 굵게 표현
tfoot : 


#### 병합

표를 병합하는 방법
ex) 
- 주소가 같을 때 수직으로 병합
병합하고자 하는 첫번째 부분에다 속성을 추가한다. rowspan이라는 속성을 추가한다.
<td rowspan="2"> 이면 2개의 행이 병합된다.

- 합계를 수평으로 병합
colum과 colum을 합친다. 속성을 colspan이라는 속성을 추가한다.
<td colspan="3">이면 3개의 열을 병합한다.


---

## 입력 양식

#### FORM 기본
로그인, 회원가입, 글작성시 입력한 정보를 서비스를 제공하는 서버에 전송할 때 사용하는 글자를 입력하는 것들 무언가를 선택하는 것들을 FORM이라고 한다.
사용자가 입력한 정보를 서버로 전송할 때 사용한다.
input태그 : 사용자가 어떤 정보를 입력한다.
input속성
- type : text or password 입력받는 텍스트 타입 설정, submit : 서버로 전송하는 속성
어디에 있는 서버로 전송되는가?  이것은 form 태그를 이용해서 구현한다.

서버 프로그래머 왈 : 입력받은 정보는 http://localhost/login.php로 보내주세요
form 태그
form 속성
- action : 어디로 보내야 할지를 써줄수있다. ex) action="http://localhost/login.php"
- name : input태그를 구별할 수 있게 해주는 속성으로 각 필드에 이름을 정해줄 수 있다. 이름이 있어야 서버에서 구별할 수 있다.



#### FORM 문자 입력 form_text.html
form 속성
- value : 페이지를 열었을 때 기본적으로 나타나는 힌트

textarea태그 : 여러 줄을 입력받을 때 사용하는 태그
textarea속성
- cols : 열, 한 줄에 몇글자를 넣을 수 있는지 설정
- rows : 행, 몇 줄을 입력할 수 있는지 설정


#### FORM : DROPDOWN LIST == combo box form_choic1.html
여러 개의 선택지에서 하나를 선택할 수 있게 한다.
select태그 : option태그를 포함한다.
select속성
- name : 서버로 보낼 때 필요한 구별 값
option 태그 : 하나를 선택할 수 있게 한다.
option 속성
- value : option에 나타나는 건 사람 친화적, value는 컴퓨터 친화적인 데이터로 넘겨준다.



#### FORM : RADIO, CHECKBOX form_choice2.html

사용자들로 하여금 여러개의 선택중 하나 , 복수개의 선택지를 제출할 수 있게 하는 2가지
Radio button : 버튼을 누르면 다른 버튼이 튀어나온다. 하나의 버튼만 누를 수 있다. 그럴려면 같은 이름으로 묶어주어야 한다.
name값들이 같은 것들이 그룹핑된다. 오직 하나만이 선택된다.
구현은 input태그의 type 속성을 radio로 설정하면된다.

같은 그룹에 있는 것이 여러 개가 선택될 수 잇게 하는 것
구현은 input태그의 type 속성을 checkbox로 설정한다.
페이지를 열었을 때, 미리 선택되게 하려면 checked를 써놓으면 된다.


#### FORM : BUTTON form_button.html
type="button" : javascript를 배우면 활용할 수 있다.
type="reset" : text를 적어도 리셋을 누르면 말 그대로 리셋 된다.


#### FORM : LABEL form_text.html --> form_lable.html

label태그 : 무언가의 이름표다 라는 것을 좀 더 정확하게 표현할 수 있다.
각 각의 레이블이 누구의 이름표인지 연결 시켜줘야한다. 이 때 사용하는 것이 for라는 속성이다.
- label의 for로 이름을 지정하고 input의 id속성으로 for에 입력된 것을 쓰면 됨.
<label for="id_txt">text</label>:
<input id="id_txt" type="text" name="id" value="id"></p>
커서가 움직이는 것을 확인할 수 있다.


#### FORM : METHOD form_method.html

form이하는 기능 : 사용자가 어떤 정보를 입력하고 제출하면 특정 서버 url로 전송하는 역할
get방식과 post방식의 차이
누군가가 무심코 공유했을 때 url에 모두 노출되어있어 큰일난다.
get방식 : 정보를 url로 데이터를 전달할 때가 필요할 때가 있고
post방식 : 정보를 감춰서 데이터를 전달할 때가 있다.

속성 method를 이용하여 방식을 지정할 수 있다. default는 get이다.


#### FORM : 파일 업로드 form_file.html

파일 업로드는 서버쪽에서 해야할 일이 많다
파일 업로드 시 method는 post와 enctype은 꼭 써주어야한다.
<form action="http://localhost/upload.php" method="post" enctype="multipart/form-data">
      <input type="file">
업로드한 파일을 제출하기위해서 input의 type을 submit으로 하나 추가해준다.


---