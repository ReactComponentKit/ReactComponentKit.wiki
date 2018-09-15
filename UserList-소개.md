<div align="center">
<img src="https://raw.githubusercontent.com/ReactComponentKit/UserList/master/art/UserList.png" />
</div>

지금까지 만들어본 Counter와 EmojiCollection 예제에는 비동기 액션이 필요치 않았습니다. 하지만 대부분의 앱은 비동기로 서버와 메시지를 주고 받습니다. UserList 예제는 서버와 비동기로 API를 호출하고 결과를 JSON으로 받아 화면을 업데이트하는 내용을 다룹니다. UserList 예제를 통해서 비동기 액션을 실행하는 방법을 알아봅시다.

UserList 예제에서 사용하는 API는 [https://jsonplaceholder.typicode.com](https://jsonplaceholder.typicode.com)에서 제공하는 Fake Online REST API를 사용합니다. 그 중에 사용자 목록을 다루는 [https://jsonplaceholder.typicode.com/users](https://jsonplaceholder.typicode.com/users) API를 사용합니다.

users API End Point Provider를 만들기 위해 [Moya](https://github.com/Moya/Moya)를 사용합니다. [Moya](https://github.com/Moya/Moya)에 대한 자세한 내용은 [Moya](https://github.com/Moya/Moya) 문서 중 [Basic](https://github.com/Moya/Moya/blob/master/docs/Examples/Basic.md)을 참고합니다.

아래 내용을 중점적으로 다루겠습니다.

 * 사용자 목록 불러오기
 * 사용자 삭제하기
 * 사용자 업데이트 하기
 * 새로운 사용자 추가하기
 * 로딩 컴포넌트 만들고 보여주기
 * 오류 컴포넌트 만들고 보여주기