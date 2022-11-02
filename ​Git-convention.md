## 📌 ​Git convention
### Git commit

`$ git commit -m "[태그] | 이슈번호 | 작업 설명"`
1. 총 70자를 넘지 않는다.
1. 마침표는 사용하지 않는다.
1. 작업 설명 - 명령문 형식으로 작성 + 현재 시제로 작성

태그 | 설명
-- | --
feat | 새로운 기능을 추가할 경우
fix | 버그를 고친 경우
style | 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우
refactor | 코드 리팩토링
comment | 필요한 주석 추가 및 변경
docs | 문서를 수정한 경우
test | 테스트 추가, 테스트 리팩토링
rename | 파일 혹은 폴더명을 수정하거나 옮기는 작업인 경우
remove | 파일을 삭제하는 작업만 수행한 경우

### branch 명명 규칙
Branch Name | 목적
-- | --
master | 기능 결합
feature/{issue-number} | 기능 개발
hotfix/{issue-number} | 기능 오류 수정
