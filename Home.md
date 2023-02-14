촉촉한..플레이...리스트....촥촥🤗
팀 그라운드 룰, 스프린트 과정의 기록을 남기는 공간입니다 :)

---

# 🔏 Code & GitHub Convention

## 💬 Code Convention
- `**CamelCase**`
- 모든 네이밍은 사전에 공유없이 줄이지 않기..!
- Builder
- API 형식 : `@RequestMapping`으로 중복 URI 작성 후, `@Post,Get,Put,DeleteMapping`으로 개별 메서드 설정
- ex) ![스크린샷 2022-12-02 오후 6.40.25.png](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/e15d5207-9173-4510-b6aa-ab24776a940d/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-12-02_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_6.40.25.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20230214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20230214T141039Z&X-Amz-Expires=86400&X-Amz-Signature=43f0b1f5b16b19f862d80b4229753298c15f077d3b5826d55729c3d46269cb8d&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA%25202022-12-02%2520%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE%25206.40.25.png%22&x-id=GetObject)
- API별 각 HttpStatus 지정
- AOP
  - Response T data
  - Exception Handler (Error Code)
- Timestamped (BaseEntity)

## <img src="https://user-images.githubusercontent.com/83333217/218765079-078c6226-9ea8-484a-b264-21785ff6770f.png" width="22" align="baseline" /> GitHub Convention
- 커밋 메세지 영어 사용
- YYMMDD {message}
- Issue 해결시 commit 에 Issue번호 참조 **必**

# 📁 Folder Structure
<img src="https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F77069077-75a2-4fe0-af76-004afe7e9292%2F%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2022-12-03_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%258C%25E1%2585%25A5%25E1%2586%25AB_12.23.23.png?id=9669b788-de38-4366-bc6f-1811a48a1d81&table=block&spaceId=963c3701-905e-4d83-9b0c-203c97fdc6d7&width=2000&userId=c34bdeec-7162-432d-a04e-1e67e070965f&cache=v2" width="400" />