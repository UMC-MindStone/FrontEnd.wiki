
<img width="680" alt="스크린샷 2025-01-07 오후 8 45 55" src="https://github.com/user-attachments/assets/c3bc45a2-8d00-429f-b1c0-32ef3b2ee492" />

# Git Flow
1. `develop` 브랜치를 기준으로 한 `feature` 브랜치를 따서 작업을 진행한다. 

    * 맡은 기능별로 branch 이름을 정한다. (feature/tutorial)

2. 작업이 완료된 `feature` 브랜치는 `develop` 브랜치로 병합한다.

    * Pull Request 를 통해 작업 내용을 Review 받은 후 해당 PR 을 Merge 하는 방식으로 진행한다.

3. 다음 출시 버전을 위해 개발 중인 `develop` 브랜치에서 `release` 브랜치를 따서 배포를 위한 준비한다.
  
    * 이때 발견되는 버그들은 `release` 브랜치에서 바로 반영한다.

4. 충분한 테스트 후에, 일정한 주기로 (일반적으로는 배포하고자 하는 버전 단위) `main` 브랜치로 Merge 하여 제품을 출시한다.

5. 상용 배포 이후, `release` 브랜치에서 미처 발견되지 못한 새로운 버그들은 `hotfix` 브랜치에 바로 반영한다.



## `main`
제품 출시 버전을 관리하는 메인 브랜치.

검증된 파일만 메인 브랜치에 올라갈 수 있다.


## `develop`
`main`에서 뽑아서 만들고 작업을 하는 브랜치.

해당 브랜치에서 작업을 진행한다.

기능 구현이 끝난 `feature` 브랜치가 이곳으로 병합된다.


## `feature`
`develop`에서 뽑아서 만들고, 특정 기능 개발을 위한 브랜치.

기능 개발이 완료되면 `develop` 브랜치로 병합한다.

이름 형식: feature/기능이름 (예: `feature/login`, `feature/dashboard`)


## `release`
배포 전 코드 최종 점검 및 수정하는 브랜치.

`develop` 브랜치에서 생성되며, 완료 후 `main` 브랜치와 `develop` 브랜치로 병합한다.

이름 형식: release-버전 (예: `release-1.0.0`)


## `hotfix`
긴급 버그 수정을 위한 브랜치.

배포된 버전에서 발견된 버그를 빠르게 수정한다.

`main` 브랜치에서 바로 생성되며, 수정 완료 후 `main`과 `develop`에 병합한다.

이름 형식: hotfix/버그내용 (예: `hotfix/login-bug`)







