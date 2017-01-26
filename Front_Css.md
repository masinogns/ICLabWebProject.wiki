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
> │   ├── bootstrap.js
> │   └── bootstrap.min.js
> └── fonts/
>     ├── glyphicons-halflings-regular.eot
>     ├── glyphicons-halflings-regular.svg
>     ├── glyphicons-halflings-regular.ttf
>     ├── glyphicons-halflings-regular.woff
>     └── glyphicons-halflings-regular.woff2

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

div class="container" : 양 옆에 패딩을 주고 가운데로 정렬시킨다.
div class="container-fluid" : 고정된 width에 따르고 전체를 다 쓴다.


Bootstrap Grid
![](https://firebasestorage.googleapis.com/v0/b/testfirebase-85fba.appspot.com/o/bootstrapGrids.PNG?alt=media&token=86591fac-4cf0-45a6-9a97-eb1736acdfbb)

