# 💜M'PL💜
`촉촉한..플레이...리스트....촥촥🤗`  

피부에 영양을 충전하는 앰플처럼 마음에 감성을 충전하는 Music PLaylist 프로젝트의 팀 그라운드 룰, 스프린트 과정의 기록을 남기는 공간입니다 :)

---

# 🔏 Conventions
## <img src="https://user-images.githubusercontent.com/83333217/218765079-078c6226-9ea8-484a-b264-21785ff6770f.png" width="22" align="baseline" /> GitHub Convention
### 🌿 Branch Naming
 **git-flow 간략히 사용**
``` markdown
- `main`: 최종 브랜치 `main`
- `develop`: 개발 브랜치 `develop`
- `feature`: 기능 브랜치 `feature/#이슈번호`
- `bug`: 버그 브랜치 `bug/#이슈번호`
- `refactor`: 리팩토링 브랜치 `refactor/#이슈번호`
```

### ✅ Commit Convention
- 대소문자 구분 필수
- 커밋 메세지 영어 사용 ex) `Feat: 유저 프로필 GET 기능 추가 #이슈번호`
- YYMMDD {message}
- Issue 해결시 commit 에 Issue번호 참조 **必**

``` markdown
- `Feat`: 새로운 기능을 추가할 경우
- `Fix`: 버그를 고친 경우
- `Design`: CSS 등 사용자 UI 디자인 변경
- `!BREAKING CHANGE`: 커다란 API 변경의 경우
- `!HOTFIX`: 급하게 치명적인 버그를 고쳐야하는 경우
- `Style`: 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우
- `Refactor`: 프로덕션 코드 리팩토링
- `Comment`: 필요한 주석 추가 및 변경
- `Docs`: 문서를 수정한 경우
- `Test`:테스트 추가, 테스트 리팩토링(프로덕션 코드 변경 X)
- `Chore`: 빌드 테스트 업데이트, 패키지 매니저를 설정하는 경우(프로덕션 코드 변경 X)
- `Rename`: 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우
- `Remove`: 파일을 삭제하는 작업만 수행한 경우
```


## 💬 Code Convention
- `컴포넌트`: PascalCase
- `변수` : camelCase
- `상수` : SCREAM_SNAKE_CASE
- `폴더` : camelCase (너무 길어지는 경우만!)
- `이미지, svg 파일` : kebab-case / assets에 위치하도록 하기 (next는 Public)
- `함수` : camelCase / 동사 + 명사로 이름만 봐도 어떤 기능을 하는 함수인지 알 수 있도록 / 화살표 함수 사용 / 함수 하나 당 하나의 일
- `폴더 구조` : 페이지 단위(6개), 공통 부분은 따로 설정

→ 커밋 전 `console.log`지우기, **필요없는 주석 지우기**  
→ `const`를 우선으로 사용하고 필요할 때 `let`을 쓰고 `var`는 쓰지 않기  
→ 타입스크립트 **any 지양**  

# 📁 Folder Structure
<img src="https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F77069077-75a2-4fe0-af76-004afe7e9292%2F%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2022-12-03_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%258C%25E1%2585%25A5%25E1%2586%25AB_12.23.23.png?id=9669b788-de38-4366-bc6f-1811a48a1d81&table=block&spaceId=963c3701-905e-4d83-9b0c-203c97fdc6d7&width=2000&userId=c34bdeec-7162-432d-a04e-1e67e070965f&cache=v2" width="400" />