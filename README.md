<div align="center">

# ⚡ FastAPI Course Practice

**빈 파일에서 시작해 인증·DB·테스트·배포까지, FastAPI 백엔드를 직접 만들어 보는 기록**

<br>

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

</div>

<br>

## 📌 소개

Udemy의 [FastAPI - The Complete Course (Beginner + Advanced)](https://www.udemy.com/course/fastapi-the-complete-course)를 수강하며 작성한 코드를 모아 둔 저장소입니다.

LLM 에이전트 애플리케이션을 서비스로 내놓으려면 결국 API 서버가 필요하고, Python에서는 FastAPI가 그 자리를 가장 많이 맡고 있습니다. 이 저장소는 그 기반을 손에 익히기 위한 연습 공간입니다.

강의의 완성 코드를 내려받아 실행해 보는 대신, 모든 코드를 **빈 파일에서 직접 작성**합니다. 요청 하나가 들어와 검증되고, DB를 거쳐, 응답으로 나가기까지의 흐름을 설명할 수 있게 되는 것이 목표입니다.

<br>

## 🗺️ 학습 로드맵

강의의 프로젝트 순서를 따라가며, 끝낸 단계는 ✅로 바꿉니다.

|     | 단계                                            | 만드는 것           | 다루는 내용                                                                                         |
| :-: | ----------------------------------------------- | ------------------- | --------------------------------------------------------------------------------------------------- |
| ⬜  | **Python OOP**                                  | 객체 지향 복습 예제 | 추상화, 생성자, 캡슐화, 상속, 다형성, 합성                                                          |
| ⬜  | **Project 1**<br>Request Method Logic           | Books API           | 엔드포인트 정의, path·query parameter, GET·POST·PUT·DELETE                                          |
| ⬜  | **Project 2**<br>Move Fast with FastAPI         | Books API 2         | Pydantic 요청 검증, `Field` 제약, path·query 검증, 상태 코드, `HTTPException`                       |
| ⬜  | **Project 3**<br>Complete RESTful APIs          | Todo API            | SQLAlchemy ORM과 모델, DB 세션 의존성 주입, Todo CRUD                                               |
| ⬜  | **Project 3**<br>Authentication & Authorization | Todo API + 사용자   | 라우터 분리, 일대다 관계와 외래 키, 비밀번호 해싱, JWT 발급·검증, 사용자별 접근 제어, 관리자 라우터 |
| ⬜  | **Production Database**                         | PostgreSQL 연결     | SQLite에서 PostgreSQL로 전환                                                                        |
| ⬜  | **Project 3.5**<br>Alembic Data Migration       | 마이그레이션        | revision 작성, upgrade·downgrade                                                                    |
| ⬜  | **Project 4**<br>Unit & Integration Testing     | 테스트 코드         | pytest 기초와 fixture, 테스트용 DB와 의존성 교체, 라우터별 API 테스트                               |
| ⬜  | **Deployment**                                  | 배포                | Render 배포, 운영용 PostgreSQL 연결                                                                 |

<br>

## 📂 저장소 구성

강의의 프로젝트 단위를 그대로 폴더로 나눕니다. 단계를 진행하면서 하나씩 추가됩니다.

```
fastapi-course-practice/
├── OOP/                # 객체 지향 복습
├── Project 1/          # Books API
├── Project 2/          # Books API 2 (검증, 상태 코드)
├── Project 3/          # Todo API (DB, 인증)
├── Project 3.5/        # Alembic 마이그레이션
└── Project 4/          # 테스트
```

<br>

## ✍️ 기록 원칙

- 강의 섹션 하나를 끝낼 때마다 커밋합니다.
- 강의와 다르게 작성했거나 따로 실험한 내용은 커밋 메시지에 남깁니다.
- 강사의 완성 코드는 이 저장소에 포함하지 않습니다.

<br>

## 🙏 참고

- 강의: [FastAPI - The Complete Course (Beginner + Advanced)](https://www.udemy.com/course/fastapi-the-complete-course) · Eric Roby
- 강의 코드: [codingwithroby/fastapi-the-complete-course](https://github.com/codingwithroby/fastapi-the-complete-course)
