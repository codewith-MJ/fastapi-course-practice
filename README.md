# fastapi-course-practice

FastAPI 강의를 들으며 코드를 직접 따라 작성하는 연습 저장소입니다.

## 왜 만들었나

- LLM 에이전트 애플리케이션을 서비스로 제공하려면 API 서버가 필요하고, Python 생태계에서는 FastAPI가 가장 널리 쓰입니다.
- 강의를 보기만 하면 남는 것이 적어서, 완성 코드를 내려받아 쓰지 않고 빈 파일에서 시작해 한 줄씩 직접 작성합니다.
- 섹션이 끝날 때마다 커밋해서 학습 진행 기록으로 남깁니다.

## 배우는 내용

강의의 프로젝트 순서를 그대로 따라갑니다. 끝낸 항목에 체크합니다.

| 진행 | 프로젝트 | 만드는 것 | 연습하는 내용 |
|---|---|---|---|
| [ ] | Project 1 | Books API | 경로 정의, path·query parameter, HTTP 메서드별 CRUD |
| [ ] | Project 2 | Books API 2 | Pydantic으로 요청 검증, 상태 코드, 예외 처리 |
| [ ] | Project 3 | Todo 앱 | SQLAlchemy로 DB 연결, 라우터 분리, 비밀번호 해싱과 JWT 인증 |
| [ ] | Project 3.5 | Todo 앱 | Alembic으로 DB 마이그레이션 |
| [ ] | Project 4 | Todo 앱 | pytest로 API 테스트 |
| [ ] | Project 5 | Todo 앱 | Jinja2 템플릿으로 화면 붙이기 |

## 연습 방식

- 폴더 구조는 강의와 같게 둡니다(`Project 1/`, `Project 2/` ...).
- 강사의 완성 코드는 이 저장소에 넣지 않고, 막혔을 때 비교하는 용도로만 봅니다.
- 강의와 다르게 작성했거나 따로 실험한 부분은 커밋 메시지에 적습니다.

## 출처

- 강의: FastAPI - The Complete Course (Eric Roby)
- 강의 코드: https://github.com/codingwithroby/fastapi-the-complete-course

이 저장소의 코드는 위 강의를 따라 작성한 학습용 코드입니다.
