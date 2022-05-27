```
type[(scope)]: Subject under 50 characters[(#issueNum)]

body(under 72 characters per line)

footer
```


### Types(비즈니스 로직 관련 O)
- feat      : 새로운 기능
- fix       : 버그 수정
- refactor  : 리팩토링(추가나 수정이 아닌 코드 변경)

### Types(비즈니스 로직 관련 X)
- style     : 코드 스타일(white space, formatting, colons)
- move      : 코드 내용 자체는 수정이 없는 이동. 파일, 디렉토리 구조 변경.
- docs      : 문서 추가, 수정, 삭제
- chore     : 설정 파일(패키지 매니저 등)
- build : 시스템/외부 종속성에 영향을 미치는 변경사항 (npm, gulp, yarn 레벨)
- ci    : ci구성 파일 및 스크립트 변경
- perf      : 성능 개선
- test      : 테스트 추가, 수정, 삭제
- revert    : 작업 되돌리기

### Subject
커밋의 의도. 
첫 글자는 대문자로 작성하기.
명령형 문장.
끝에 문장부호 붙이지 말기.

### body
'어떻게'보다 '무엇'을 '왜' 했는지

### Footer
- `Resolves: #0`      : 해결된 이슈 번호
- `See also: #0, #0`  : 참고할 이슈 번호
- `Co-authored-by: name <name@mail.com>`
