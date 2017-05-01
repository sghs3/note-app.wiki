# My Note App

## 컴퓨터공학과 2013043122 고홍식
### 1.사용한 언어 및 프레임 워크 
•html, javascript, node js, sqlite3(DB), polymer, web component in Polymer into bower 

###2.기능 소개 
•기본적인 노트 기능(등록)) + 추가적인 기능 (달력, 수식(equation) 에러)
 
### 3.사이트 구성 
•index -> 메모된 노트의 목록화면, 우측 텝에 노트 작성, 그외 기능을 할 버튼이 있어 클릭시 해당 사이트 이동 
•app.js -> express서버 열리고 모든 기능을 제어, db(sqlite3) 연동해서 데이터 저장 
•write-view.html -> note의 내용을 적는 곳, save 버튼을 통해 데이터가 api경로로 전송되며 서버에서 back end 기능을 수행(DB에 등록) 
•memories-view.html -> 저장된 note의 냉을 불러온다. 불러올 시에 DB에 담겨있는 내용들을 No(prinary and auto increment key) 순서로 정렬하여 차례대로 출력헌다. 
•monthly-view.html -> 달력을 보여주는 사이트로 해당하는 일에 일정을 표시해둔다.

### 4.파일 분석 및 코드 분석 
1)app.js -express server이고 다른 파일을 import해서 기능을 다양한 내부적 기능을 수행 
2)/routes/resst_api.js -db와 연동해서 데이터 교환하는 작업을 수행 (note의 내용을 저장, 수정, 삭제 기능을 할 수 있음) *note 내용 저장/삭제/수정 기능 원리는 write-view.html에서 save버튼을 클릭시 이 페이지에 있던 내용이 데이터가 되어 api경로를 통해 app.js로 전송이 되고 app.js는 미리 선언된 /routes/resst_api.js의 명령을 통해 sqlite3와 연동해서 데이터를 DB에 저장을 한다. 후에 클라이언트에게는 memories-view.html을 보여주며 이 사이트에는 목록화된 DB를 불러와 저장했던 note의 내용을 출력해준다. 3)Polymer의 최대 무기는 webcomponent로 해당 사이트에 다양한 소스를 얻어 더 양질의 사이트를 만들고, 또 시간을 절약해줄 수 있다.

5.reference

•기본 뼈대 -> 교수님 강의 예제 •https://www.webcomponents.org/ •google.com

### *App packaging은 install후 기능을 시도 했는데 되지 않았습니다. 문제의 원인을 알아보고 다시 수정하도록 하겠습니다. 죄송합니다. 