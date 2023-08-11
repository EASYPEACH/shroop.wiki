# Git branch 전략
Git branch는 기본적으로 4가지의 브랜치를 사용하여 운영한다.

- 주요 브랜치 - `main`, `backend`, `frontend`
- 서브 브랜치 - `feat`

1. Projects에서 칸반 보드 형태로 해당 주기에 맞는 Projects를 생성한다.
2. Issues에서 이슈 생성(작업 티켓) + Milestone과 연동시킨다.
3. `backend`, `frontend`에서 해당 브런치 이슈 생성한다.  
   feat/이슈번호-구현내용-작업구분   
   ex) feat/6-login-api-be
4. 작업 완료 후(commit->push), 작업 브랜치 -> `backend`, `frontend`로 PR (PR은 Projects - 해당 Sprint 주기와 연동시킨다)
5. Merge 하기 전에, 코드 리뷰 진행(협업) -> 반영 사항을 수정하여 추가 commit 후 merge
6. `backend`, `frontend` 브랜치에서 배포하여 기능 동작을 확인한다. (FE 배포 방법, BE 배포 방법)
7. 배포 가능한 상태가 되면, `backend`, `frontend` -> main 브랜치로 PR & Merge
- commit message는 Create a merge commit 작성한다.
9. 상용 환경에 main 브랜치로 배포하여 기능 동작을 확인한다. (FE 배포 방법, BE 배포 방법)