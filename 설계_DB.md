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

## ER(Entity Relationship) 다이어그램

- ER_diagram_1
![1](https://firebasestorage.googleapis.com/v0/b/testfirebase-85fba.appspot.com/o/ER_diagram_1.jpg?alt=media&token=dcffce72-f720-4986-bbd4-c1cde42f45a3)

- ER_diagram_2
![2](https://firebasestorage.googleapis.com/v0/b/testfirebase-85fba.appspot.com/o/ER_diagram_2.jpg?alt=media&token=3de3972a-6d72-4c88-8e9f-caa649a74f67)

- ER_diagram_3
![3](https://firebasestorage.googleapis.com/v0/b/testfirebase-85fba.appspot.com/o/ER_diagram_3.jpg?alt=media&token=56966135-20a4-410a-a949-6f4cf888492c)

- ER_diagram_4
![4](https://firebasestorage.googleapis.com/v0/b/testfirebase-85fba.appspot.com/o/ER_diagram_4.jpg?alt=media&token=90593c37-4f21-4c49-8bb6-60b8a0d23d0b)

- ER_diagram_5
![5](https://firebasestorage.googleapis.com/v0/b/testfirebase-85fba.appspot.com/o/ER_diagram_5.jpg?alt=media&token=733519a2-c16a-42b3-9556-32126161f7b8)

