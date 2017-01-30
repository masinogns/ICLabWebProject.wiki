## 웹 페이지에서 DB와 관련된 것들 정리.

#### 메인 페이지 
- 인터넷 컴퓨팅 소개
- 공지사항( 게시판 )
  - no. *, 제목, 작성자

#### 멤버 학생 소개 페이지
- 이름, 번호, 생년월일, 소개 (or 다짐), 사진, {참여한 프로젝트, 이력 ( 수상 경력 ... ) 일단 생략}

#### 연구 활동 소개 페이지
- 연도, 활동 내용

#### 프로젝트 페이지
- 프로젝트 ( 게시판 ) 보기
  - 프로젝트 명, 제목, 작성자, 일시, 조회

- 작성 페이지
  - 프로젝트 번호, 제목, 내용, 파일 첨부

#### 레포트 페이지
- 레포트 ( 게시판 ) 보기
  - 과제명, 제목, 작성자, 일시, 조회

- 작성
  - 과제명, 제목, 내용, 파일 첨부

---

## 글로 표현 해봄.

'학생'과 관계있는 데이터베이스

- 학생이 레포트 게시판에 레포트 관련 글을 쓰고 파일을 올린다.(추가, 변경, 삭제) ;; ER_diagram_1
- 학생이 프로젝트 게시판에 프로젝트 관련 글을 쓰고 파일을 올린다.(추가, 변경, 삭제) ;; ER_diagram_2


'관리자'와 관계있는 데이터베이스

- 메인페이지 ;; ER_diagram_3
  - 관리자가 인터넷 컴퓨팅 소개를 관리한다.(추가, 변경, 삭제)
  - 관리자가 공지사항 게시판을 관리한다.(추가, 변경, 삭제)
- 관리자가 연구 활동 소개 페이지를 관리한다.(추가, 변경, 삭제) ;; ER_diagram_4
- 관리자가 멤버 학생 소개 페이지를 관리한다.(추가, 변경, 삭제) ;; ER_diagram_5

---

## ER(Entity Relationship) 다이어그램 , 개념적 모델링

- ER_diagram_1
![1](https://firebasestorage.googleapis.com/v0/b/testfirebase-85fba.appspot.com/o/ER_diagram_1.jpg?alt=media&token=a112d06c-9c64-43c5-aa53-8f1b55b877de)

- ER_diagram_2
![2](https://firebasestorage.googleapis.com/v0/b/testfirebase-85fba.appspot.com/o/ER_diagram_2.jpg?alt=media&token=74543076-31b5-4509-a608-4205359eccaa)

- ER_diagram_3
![3](https://firebasestorage.googleapis.com/v0/b/testfirebase-85fba.appspot.com/o/ER_diagram_3.jpg?alt=media&token=70ed29f8-ed22-4637-88c0-aa4e90acfb34)

- ER_diagram_4
![4](https://firebasestorage.googleapis.com/v0/b/testfirebase-85fba.appspot.com/o/ER_diagram_4.jpg?alt=media&token=0c9eff4d-fb62-4990-a1d6-0388f18d84e0)

- ER_diagram_5
![5](https://firebasestorage.googleapis.com/v0/b/testfirebase-85fba.appspot.com/o/ER_diagram_5.jpg?alt=media&token=544b7cb9-413b-4850-a872-40ce37f4a34a)

---

## 논리적 모델링

ER_diagram_1
- 학생(<u>학생_멤버넘버</u>, 학번, 이름, 번호)
- 레포트 게시판(<u>과제번호</u>, 과제명, 제목, 내용, 파일첨부)
- 레포트 수행(<u>과제번호(FK)</u>, <u>학생_멤버넘버(FK)</u>, 수행내용, 수행일자, 조회)

ER_diagram_2
- 학생(<u>학생_멤버넘버</u>, 학번, 이름, 번호)
- 프로젝트 게시판(<u>프로젝트번호</u>, 프로젝트명, 제목, 내용, 파일첨부)
- 프로젝트 수행(<u>프로젝트번호(FK)</u>, <u>학생_멤버넘버</u>, 수행내용, 수행일자, 조회)

ER_diagram_3
- 관리자(<u>관리자_멤버넘버</u>)
- 공지사항 게시판(<u>공지사항번호</u>, 제목, 내용)
- 공지사항 관리(<u>공지사항번호(FK)</u>, <u>관리자_멤버넘버(FK)</u>, 수행내용, 수행일자, 조회)

ER_diagram_4
- 관리자(<u>관리자_멤버넘버</u>)
- 연구활동소개 페이지(<u>연도</u>, 활동 내용)
- 연구활동 관리(<u>연도(FK)</u>, <u>관리자_멤버넘버(FK)</u>, 관리내용, 수행일자, 조회)

ER_diagram_5
- 관리자(<u>관리자_멤버넘버</u>)
- 멤버학생소개 페이지(<u>학생_멤버넘버(FK)</u>, 소개, 이력)
- 멤버학생소개 관리(<u>학생_멤버넘버(FK)</u>, <u>관리자_멤버넘버(FK)</u>, 관리내용, 수행일자)

---

## 물리적 모델링
