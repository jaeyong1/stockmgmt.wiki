author : jaeyong1@naver.com
이 wiki page는 stockmgmt 과제를 진행중에 코드설명을 하기위한 페이지 입니다.

<구현준비>
- STS는 짧은경로에 압축을 풀어야 됨
- 프로젝트이름은 stockmgmt가아닌 다른이름의 폴더를 생성해서 git clone 진행..
- 프로젝트 우클 -> Maven -> Update project
- 프로젝트 우클 -> Maven항목에서 Active Maven Profile에 있는 pom.xml를 지워서 공란으로 해야함
- cafe24는 mysql 외부ip 접속허용. 나의현재공인ip로변경필요.

<브링업단계>
패키지 별로 업무를 다르게 가져감
- pom.xml설정 : 내부톰캣을 위해 dependency에 tomcat-embed-jasper 추가
- pom.xml설정 : JDBC를 위해 dependency에 mybastis 와 mybastis-spring 추가
- Controller패키지 : 처음 접근하는 레이어
- config패키지 : views폴더의 jsp를 연결하기 위한 설정 
- domain패키지 : 모델(주고받는클래스단위)을 정의하고, getter setter구현
- service패키지 : 실제 로직을 구현하는 레이어
- dao 패키지 : 데이터베이스와 연결 레이어
- src/main/webapp에 /WEB-INF/views/index.jsp 생성
- src/main/resources/application.properties 에 DB연결설정
- src/main/resources/mapper/mymapper.xml 생성, DB컬럼명과 모델(클래스)의 변수명을 매핑시킴

Maven clean -> Maven install -> spring boot app 순으로 실행

<git push>
C:\www\stockmgmt>git push origin master