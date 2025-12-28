# web_study

Spring Framework 웹 개발 학습 프로젝트입니다.

## 기술 스택

- **Backend**: Spring Framework 3.2.9
- **ORM**: MyBatis 3.0.6
- **Database**: MySQL
- **View**: JSP, JSTL
- **Build**: Maven
- **Language**: Java 1.7
- **JSON**: Jackson, Gson

## 프로젝트 구조

```
web_study/
└── study20_webproject/
    ├── src/main/java/          # Java 소스 코드
    ├── src/main/webapp/        # 웹 리소스 (JSP, 설정)
    │   └── WEB-INF/views/      # View 파일
    └── pom.xml                 # Maven 설정
```

## 주요 학습 내용

- Spring MVC 패턴 이해
- MyBatis를 이용한 데이터베이스 연동
- RESTful API 설계
- JSON 데이터 처리

## 실행 방법

1. MySQL 데이터베이스 설정
2. Maven 의존성 설치: `mvn install`
3. 웹 서버(Tomcat 등)에 배포
