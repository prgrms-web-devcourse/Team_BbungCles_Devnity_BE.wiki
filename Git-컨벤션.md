## Branch 규칙

---

- **Git Flow** 전략을 사용해요
    - 프론트엔드, 백엔드 모두 `main`, `develop`, `feature` 브랜치를 필수적으로 사용하도록 해요
        - `main` : 최종 배포용 브랜치
        - `develop` : 개발 단계에서 개발 서버로 배포되는 브랜치 (default)
        - `feature/1-user-login` : 개인이 맡은 기능을 구현하는 브랜치

## Issue 규칙

---

- Jira를 사용하지 않고 **GitHub Projects** 기능을 사용합니다.
    - 따라서 Jira의 **티켓번호==이슈번호** 라고 생각하고 프로젝트를 진행합니다.
- 이슈를 생성할 때 **Assignees**를 잊지마세요!
    - 누가 생성한 이슈인지 바로 확인할 수 있도록 항상 Assignees를 달아주도록 해요
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/da8fff4d-d1ef-45b0-aa47-bd73bc6fbf6f/Untitled.png)
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/608c33e9-424f-4a90-89ce-1cff4ef0996e/Untitled.png)
    

## Commit message 규칙

---

1. 사람들이 가장 많이 사용하는 prefix를 사용하도록 해요 **(총 7개)**

| prefix | 설명 |
| --- | --- |
| feat | 새로운 기능 추가 관련 |
| test | 테스트 코드 작성 및 CI/CD 테스팅 |
| refactor | 코드 리팩토링, 기능향상 |
| chore | 빌드 업무 수정, 패키지 매니저 수정 등 설정 관련 |
| fix | 버그 수정 |
| style | 코드 포맷, 스타일 수정 |
| docs | 문서 수정 |
1. 커밋과 관련된 이슈번호를 꼭 붙여주도록 해요
    - 띄어쓰기를 주의해주세요!!

```java
feat: 어쩌구 기능 구현 (#1)
```