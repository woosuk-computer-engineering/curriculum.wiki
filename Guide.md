## Email

*  `git config --global user.email "you@example.com"`
*  `git config --global user.name "Your Name"`

## Clone

* "https://github.com/woosuk-computer-engineering/curriculum.git" 를 로컬 저장소에 클론 받습니다.

   `git clone https://github.com/woosuk-computer-engineering/curriculum.git`

## Dev Enviroment
* node.js install
* node.js가 설치되어 있지 않으면 다음 링크를 클릭해서 설치해주세요.

* 프로젝트 폴더로 이동

   `cd curriculum`

* node_modules 설치

   `npm i` or `npm install`

* 서버 시작

   `npm run s`

    http://localhost:1614 에 접속

## Add Issue
* 이슈 페이지로 이동합니다.
* New issue 버튼을 클릭합니다.
* Assignees 등록 본인 아이디를 선택합니다.
* Label 등록 이슈 상황에 맞는 라벨을 등록합니다.

* 예시

 <img src="https://user-images.githubusercontent.com/67222557/92565217-42af2b80-f2b5-11ea-8506-18fcc11ece26.PNG" width="800" height="350">

## Branch
* 브랜치 만들기

  - 브랜치 규칙 : {본인이름or닉네임}/{feature/modify/fix/refactor}#{이슈번호}

              예시:) 기능추가 이슈 : yunhes45/feature#1

              기능수정 이슈 : yunhes45/modify#2

              버그수정 이슈 : yunhes45/fix#3

              리팩토링 이슈 : yunhes45/refactor#4 

  - ex) git branch yunhes45/feature#1
* 브랜치 이동

  - git checkout yunhes45/feature#1

* 브랜치에 해당하는 작업을 진행

## Commit
* 모든 변경사항 스테이징

   `git add .`

* commit

  - 커밋 규칙 : [#{이슈번호}] {feat/fix/refactor/modify/chore}: {내용} 

   - `예시:) [#1] feat: 타이틀 수정`

   -  `git commit -m "[#1] feat: 타이틀 수정"`

## Push

   -  `git push origin yunhes45/feature#1 <-- 커밋한 브랜치명`

## Pull request
* Pull request 보내기

   본인이 만든 브랜치에 푸쉬를 하면 다음과 같이 풀 리퀘스트를 보낼 수 있는 팝업이 나타납니다.

   Compare&pull request 클릭

     - base : 병합할 브랜치 (기본:develop)
     - compare : 병합될 브랜치
     - Title : 풀리퀘스트 제목
     - Contents : 풀리퀘스트 내용
     - Reviewers : 풀리퀘스트를 검토할 사람(본인 제외 두명 선택)
     - Assignees : 할당자(본인 선택)
     - Labels : 관련된 라벨 선택

 <img src="https://user-images.githubusercontent.com/67222557/92579242-eacdf000-f2c7-11ea-99f8-02aca39b3dc5.PNG" width="800" height="350">


* Review & Comment

   - Review

     Pull request의 Files change탭을 클릭하여 업데이트된 코드를 확인할 수 있음

   - Comment

     풀리퀘스트에 대한 댓글(건의/요청)

* Pull Request 받기

     Merge Pull request 버튼 클릭 Confirm merge 클릭 충돌이 있으면 충돌을 해결하고 merge 없으면 바로 merge

     develop 브랜치의 커밋을 확인하면 merge된것을 확인할 수 있음
