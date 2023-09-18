## commit
- commit 규칙은 다음과 같습니다.
- [fix/feat/...]: 한국어로 변경사항
  - fix, feat 등은 소문자 처리할 것
  - 이모지 사용하지 않음.

## branch
- branch 명은 다음과 같이 설정합니다.
- fix/작업내용-#이슈번호
- main (배포)
  - https://42manito.com
- dev (개발 중, 작업단위)
  - https://dev.42manito.com

**Example**
```
               ver1.0            ver 1.1   ver 1.1.1
main            o-----------------o---------o
                |                 |         |
hotfix          |                 |         o
                |                 |         |
dev ------------o-o-o-o-o-o-------o---o---o-o-----o------o
                | | | | | |                (sync)
feat/? -o-o-o-o-o | | | | |
(fork repo)       | | | | |
feat/?? -o-o-o-o--o . . . . 
.                   . . . .
.                   . . . .
.                   . . . .
```

## merge
- 작업은 다음과 같이 진행합니다.
- fork repo에서 branch 생성
- 이후 해당 브랜치를 dev 에 PR 요청
- Review 의 경우 2인 이상 approve
- dev 에 Merge 할 경우 Squash merge 를 해야합니다.
- main 에 merge 되는 커밋명은 버전으로 관리합니다.