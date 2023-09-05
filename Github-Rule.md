## GitFlow 전략
> 참고문헌: [우린 Git-flow를 사용하고 있어요](https://techblog.woowahan.com/2553/)
- PR merge 조건: 코드리뷰 최소 1개 이상
- master(main) : 제품으로 출시될 수 있는 브랜치
- **develop** : 다음 출시 버전을 개발하는 브랜치
- **feature** : 기능을 개발하는 브랜치
    - `예시: feature-login`
- release : 이번 출시 버전을 준비하는 브랜치
- hotfix : 출시 버전에서 발생한 버그를 수정 하는 브랜치