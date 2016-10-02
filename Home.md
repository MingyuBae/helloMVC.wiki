# hello MVC 소개 #
hello MVC는 기본적인 회원가입, 로그인 기능이 있는 웹 프로젝트입니다.

사용 언어, 기술은 Java, Sevlet, JSP를 이용하여 제작하였으며 빌드 스크립트는 Maven을 사용하였습니다.

## 목차 ##
1. 사용법
2. 구조
3. 작동방식

## 1. 사용법 ##

## 2. 사용법 ##

## 3. 구조 ##
```
helloMVC/
├── src/
│   ├── controller
│   │   ├── DoLogin.java
│   │   ├── DoRegister.java
│   │   └── Home.java
│   ├── model
│   │   └── Customer.java
│   └── service
│       └── CustomerService.java
├── webContent/
│   ├── META-INF
│   │   └── MANIFEST.MF
│   ├── WEB-INF
│   │   └── web.xml
│   ├── view
│   │   ├── error.jsp
│   │   ├── help.jsp
│   │   ├── loginFail.jsp
│   │   ├── loginForm.jsp
│   │   ├── loginSuccess.jsp
│   │   ├── registerForm.jsp
│   │   └── registerSuccess.jsp
│   └── index.jsp
└── pom.xml
```