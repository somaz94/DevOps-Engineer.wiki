### 1. 웹 브라우저의 동작원리

1. 사용자가 브라우저로 웹 사이트에 접속(e.g., www.example.com)
2. DNS를 통해 서버의 아이피 주소를 파악
3. 브라우저와 서버가 3 Way Handshake
4. 브라우저가 서버에게 HTTP Request(서버에게 데이터 요청)
5. 브라우저가 서버로부터 HTTP Response(서버로부터 데이터를 받음)
6. 서버로부터 받은 데이터에 HTML 파싱하여 Dom Tree 생성
7. Style 태그를 만나면 Dom 생성을 잠깐 중지하고 CSS를 파싱하여 CSSOM Tree 생성
8. 파싱 중간에 스크립트 태그가 나오면 자바스크립트 엔진에게 권한을 넘겨 자바스크립트 코드를 파싱하여 AST 코드를 생성 후 실행
9. 그리고 DOM + CSSOM = Render Tree를 생성
10. 여기까지의 과정을 Construction이라고 한다.
11. 그리고 Rendering 엔진은 Render Tree에 있는 Node를 배치(Layout)
12. UI 백엔드는 Render Tree에 있는 Node들을 돌면서 화면에 UI를 그림(Painting)
13. 마지막으로 Render Tree에 있는 Node들을 순서대로 구성(Composition)
14. 여기까지의 과정을 Operation이라고 한다.
15. 마지막으로 웹 사용자에게 결과화면을 출력(Display)

#### Reference
- [웹 브라우저의 동작원리](https://somaz.tistory.com/162)

<br/> 
