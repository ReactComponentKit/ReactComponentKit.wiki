ReactComponentKit의 상태는 State 프로토콜을 구현한 타입입니다. State는 mutable 복사본을 쉽게 만들기 위해서 값타입인 Struct를 사용하는 것이 좋습니다. State 프로토콜에는 error 속성을 정의할 것을 요구합니다. Redux 데이터 파이프라인에서 오류가 발생했을 경우 오류를 알리기 위함입니다.

아래처럼 상태를 정의할 수 있습니다.

```swift
struct UserListState: State {
    var items: [Item] = []
    var imageUrls: [String]? = nil
    var users: [Users] = []
    var currentIndex: Int = 0
    var error: (Error, Action)? = nil
}
```

평상시 구조체를 정의하듯 원하는 상태를 모두 정의할 수 있습니다. 위에서 정의한 상태를 RootViewModelType과 연결해 줘야 합니다. RootViewModelType 역할을 아래와 같습니다.

 * Store를 갖는다.
 * Store를 통해서 현재 상태를 읽어 올 수만 있다.
 * Action을 Store에 Dispatch한다.
 * Store에서 신규 상태를 전달받는다.
 * 전달 받은 신규 상태를 각 컴포넌트에 전달한다.

ReactComponentKit에서 UIViewController는 하나의 RootViewModelType을 가져야 합니다. RootViewModelType에서 상태는 Store의 set 메서드를 통해 정의됩니다. Store의 set 메서드는 아래처럼 Redux 파이프라인을 정의하는 메서드입니다.

```swift

struct UserListState: State {
    var items: [Item] = []
    var imageUrls: [String]? = nil
    var users: [Users] = []
    var currentIndex: Int = 0
    var error: (Error, Action)? = nil
}

class UserListViewModel: RootViewModelType<UserListState> {
        
    override init() {
        super.init()
        
        store.set(
            initailState: UserListState(),
            reducers: [
                StateKeyPath(\UserListState.items): itemsReducer,
                StateKeyPath(\UserListState.imageUrls): imageUrlsReducer,
                StateKeyPath(\UserListState.users): usersReducer,
                StateKeyPath(\UserListState. currentIndex): currentIndexReducer,
            ],
            middlewares: [
                logToServer            
            ],
            postwares: [
                logToConsole,
                makeUserListSectionModel
            ])
    }
    ...
}
``` 

위처럼 Redux 파이프라인을 구성할 수 있습니다. 위 코드에서 리듀서를 등록한 코드의 의미는 itemsReducer가 items 상태를 처리하는 리듀서임을 뜻합니다. 마찬가지로 imageUrlsReducer는 imageUrls상태를, usersReducer는 users 상태를 처리합니다.

```swift
...
reducers: [
    StateKeyPath(\UserListState.items): itemsReducer,
    StateKeyPath(\UserListState.imageUrls): imageUrlsReducer,
    StateKeyPath(\UserListState.users): usersReducer,
    StateKeyPath(\UserListState. currentIndex): currentIndexReducer,
],
...
```


Redux 파이프라인에서 미들웨어와 포스트웨어는 필요 없을 경우 등록하지 않아도 됩니다.

```swift
class UserListViewModel: RootViewModelType {
        
    override init() {
        super.init()
        
        store.set(
            state: [:],
            reducers: [
                StateKeyPath(\UserListState.items): itemsReducer,
                StateKeyPath(\UserListState.imageUrls): imageUrlsReducer,
                StateKeyPath(\UserListState.users): usersReducer,
                StateKeyPath(\UserListState. currentIndex): currentIndexReducer
            ]
       )
    }
    ...
}
```

## StateKeyPath

ReactComponentKit은 0.2.0버전까지 타입 정보가 지워지는 상태를 사용했습니다. 즉, [String:Any]를 상태로 정의해 사용했습니다. 사용하는 모든 곳에서 적절한 타입으로 모든 상태를 캐스팅해줘야 했기 때문에 `0.3.0부터는 타입 정보가 지워지지 않도록 상태를 정의할 수 있게 변경하였습니다.` 이를 위해 Swift4에서 도입된 KeyPath를 사용합니다. StateKeyPath는 KeyPath를 ReactComponentKit에 적용하기 위해 다시 한번 감싼 것입니다. Reducer를 Store에 등록할 때 StateKeyPath를 사용해야 합니다.

```swift
StateKeyPath(\상태구조체.상태이름): 리듀서이름
```