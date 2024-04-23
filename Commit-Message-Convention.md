[Udacity Git Commit Message Style Guide 참조](https://udacity.github.io/git-styleguide/)

# Commit Messages

## Message Structure

커밋 메시지는 세 가지 부분  
제목, 본문(optional), 꼬리말(optional)으로 구성
```
type: Subject

body

footer
```

## The Type
- feat: 새로운 기능
- fix: 버그 수정
- docs: 문서 수정
- style: 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우
- refactor: 프로덕션 코드 리팩토링
- test: 테스트 코드, 리펙토링 테스트 코드 추가, 프로덕션 코드 변경 없음
- chore: 빌드 업무 수정, 패키지 매니저 수정, 패키지 관리자 구성 등 업데이트, 프로덕션 코드 변경 없음
- comment: 주석 및 스웨거 관련

## The Subject
- 제목은 50자 이하로 작성
- 첫글자는 대문자로 작성 (영어로 작성하는 경우)
- 마침표로 끝나서는 않된다.
- 간결하고 요점적으로 작성

## The Body
- 본문은 72자 이하로 작성
- 본문 작성 시 제목과 본문 사이에 빈 줄을 필수로 작성
- 커밋에 약간의 설명이 필요한 경우에만 사용
- 내용과 이유를 설명하려면 본문에 작성

## The Footer
- 선택사항으로 이슈 트래커 ID 참조 작성

    - Fixes: 이슈 수정 중
    - Resolves: 해결된 이슈 번호

``` ex) Resolves: #12 ```

---

__*위에 해당되지 않는 내용의 경우는 내부적인 협의를 통해 작성*__