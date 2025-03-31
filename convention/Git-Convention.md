# Git Convention

## Repositories
### Naming
1. 저장소의 이름은 소문자로 한다.
2. '프로젝트이름-분류-파트(-언어 또는 프레임워크)'의 형태를 따른다
    ```
    triplog-wiki-frontend
    triplog-service-frontend-nextjs
    ```

## Branches
### Git Branch Strategy
1. 아래의 변형된 Git Flow 전략을 사용한다.
    ```
    - master
    - develop
    - feature/*
    - release/*
    ```
2. 아래의 규칙을 따른다.
    - master 브랜치는 기준 브랜치로 언제든 배포가 가능하다.
    - master 브랜치는 항상 최신 상태이며 Stable한 상태로 프로덕션에 배포되는 브랜치이다.
    - develop 브랜치는 개발 브랜치로 해당 브랜치를 기준으로 작업한 기능을 merge한다.
    - develop 브랜치는 master 브랜치에서 분기하며 release로 merge한다.
    - feautre 브랜치는 단위 기능을 개발하는 브랜치로 develop에서 분기하며 develop으로 merge한다.
    - release 브랜치는 배포(master 브랜치 merge) 전 QA를 위한 브랜로 develop에서 분기하며 master로 merge한다.
### Naming Convention
- 영어 소문자, Hyphen(-), Period(.), 숫자(0-9) 만을 사용한다.
- feature 브랜치는 feature/{기능명}의 형태를 사용하며 명확한 이름을 사용한다.
- release 브랜치는 release/{버전명}의 형태를 사용하며 아래의 버저닝 규칙을 따른다. (프로젝트에도 적용)
    - v{major}.{minor}.{patch}-{addition}
        - major: 주 버전으로 최초 릴리즈 전 까지 0으로 사용하며, 해당 버전이 같으면 이전 버전에 대한 호환성을 보장한다.
        - minor: 이전 버전과 호환 가능한 추가 기능을 배포하였을 때 변경한다.
        - patch: 버그 수정, 리빌드 등으로 인한 배포에 변경한다.
        - addition
            - snapshot.{patch}: 안정화 되지 않은 알파 버전
            - m.{patch}: 주요 기능의 안정성과 일부 기능을 수정한 버전
            - rc.{patch}: 기능이 안정화 되고 발견된 문제가 수정된 버전
            - ga: 대부분의 기능과 버전이 안정화 되고 테스트가 완료된 릴리즈 버전 (선택)
            
## Commit Messages

## Pull Requests

## Issue