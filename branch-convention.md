## 👉 branch convention

|Branch|User|
|---|---|
|`dev`|통합 브랜치|
|`dev-frontend`|FE의 개발 브랜치|
|`dev-backend`|BE의 개발 브랜치|
|`feature-개발내용-name`|feature 브랜치 (feature-작업명)|

-> dev-frontend, dev-backend 에서 branch를 다시 새로 따서 feature-개발내용-name 브랜치를 만들어 진행한다.
-> feature에서 dev-frontend, dev-backend merge할 때 pr를 보내고 코드리뷰를 진행하고 리팩토링 후에 merge한다.
-> 항상 dev 통합 브랜치에는 배포가 가능한 상태를 유지한다