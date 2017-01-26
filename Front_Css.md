HTML은 단독으로 사용될 수 있지만 CSS는 HTML이 없으면 단독으로 사용될 수 없다.

Bootstrap
반응형 프로젝트, 모바일 중심의 프로젝트를 개발하기 위한 HTML, CSS, Javascript 프레임워크이다.

---

Bootstrap 구조

> bootstrap/
> ├── css/
> │   ├── bootstrap.css
> │   ├── bootstrap.css.map
> │   ├── bootstrap.min.css
> │   ├── bootstrap-theme.css
> │   ├── bootstrap-theme.css.map
> │   └── bootstrap-theme.min.css
> ├── js/
> ....

bootstrap.css와 bootstrap.min.css가 세트로 있다.
bootstrap.css는 소스를 파악할 수 있고 bootstrap.min.css는 실질적으로 적용할 때 사용이 된다.
즉, 웹페이지 링크를 거는 것은 *.min.css이다.

---

부트스트랩 CDN

CDN을 통해서 링크를 할 때 링크를 거는 순서

> <!-- 부트스트랩과 관련된 CSS 파일을 링크해주어야 한다. 합쳐지고 최소화된 최신 CSS -->
> <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.2/css/bootstrap.min.css">

부트스트랩은 jquery를 사용하기 때문에 jquery라이브러리를 먼저 링크를 걸어주고 
그 다음에 자바스크립트와 관련된 라이브러리를 링크시켜준다.
> <!-- 부가적인 테마 -->
> <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.2/css/bootstrap-theme.min.css">

> <!-- 합쳐지고 최소화된 최신 자바스크립트 -->
> <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.2/js/bootstrap.min.js"></script>

---

div class="container" : fixed width
div class="container-fluid" : full width


[Bootstrap Grid](http://www.w3schools.com/bootstrap/bootstrap_grid_basic.asp)

![w3school](https://firebasestorage.googleapis.com/v0/b/testfirebase-85fba.appspot.com/o/bootstrapGrids.PNG?alt=media&token=86591fac-4cf0-45a6-9a97-eb1736acdfbb)

gird classes (#에 들어갈 수 있다.)
- xs (for phones)
- sm (for tablets)
- md (for desktops)
- lg (for larger desktops)

예제를 보면 다음과 같다.
> <div class="row">
>   <div class="col-#-*"></div>
> </div>
> <div class="row">
>   <div class="col-#-*"></div>
>   <div class="col-#-*"></div>
>   <div class="col-#-*"></div>
> </div>
> <div class="row">
>   ...
> </div>


먼저 div class="row"로 생성한 다음 하위에서 div class="col-#-*을 해준다.
이 대 *은 숫자가 들어갈 것이고 숫자는 위의 이미지에서 참고한다.
하나의 블럭을 총 12개의 열로 나눌 수 있고 12개의 열에 맞게 숫자를 넣어주면 될 것이다.

---

[글자에 관한 태그들 부트스트랩 효과 사용](http://www.w3schools.com/bootstrap/bootstrap_typography.asp)
- <samall> : <h1>h1 heading <small>secondary text</small></h1>
- <mark> : <p>Use the mark element to <mark>highlight</mark> text.</p>
- <abbr>
- <blockquote>
- <dl> : 멤버의 약력 사용에 활용할 수 있다.
- <code>
- <kdb>

---

[테이블에 관한 부트스트랩 효과](http://www.w3schools.com/bootstrap/bootstrap_tables.asp)

**Tip:** 약력이나 프로젝트에 사용될 수 있다.

---

[Form에 관한 부트스트랩 효과](http://www.w3schools.com/bootstrap/bootstrap_forms.asp)
Form을 볼 때 w3school목록에 Input과 관련된 목록들도 함께 보면서 회원가입과 로그인을 구현하면 된다.

3가지 타입을 제공한다.

- Vertical form (this is default) **Tip** : 회원가입과 로그인 시 이것을 사용할 수 있다.
- Horizontal form
- Inline form