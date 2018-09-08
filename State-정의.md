ReactComponentKit의 상태는 [String:Any] 타입 딕셔너리입니다. 서로 다른 타입값을 쉽게 담을 수 있도록 [String:Any]로 정의하였습니다. 물론 이에 대한 단점이 있습니다. 상태를 읽어올 때 항상 타입캐스팅을 해줘야 합니다. 

아래처럼 상태를 정의할 수 있습니다.

```swift
let state = [
    "items": [],
    "images": [],
    "users": [],
    "currentIndex": 0
    ...
]
```

원하는 상태를 모두 정의할 수 있습니다. 단, ReactComponentKit은 상태 정의를 RootViewModelType에서만 정의할 수 있도록 하였습니다. 상태 정의가 분산되지 않도록 하기 선택이었습니다. 

RootViewModelType 역할을 아래와 같습니다.

 * Store를 갖는다.
 * State를 정의한다.
 * Action을 Store에 Dispatch한다.
 * Store에서 신규 상태를 전달받는다.
 * 전달 받은 신규 상태를 각 컴포넌트에 전달한다.

ReactComponentKit에서 UIViewController는 하나의 RootViewModelType을 가져야 합니다. RootViewModelType에서 상태는 Store의 set 메서드를 통해 정의됩니다. Store의 set 메서드는 아래처럼 Redux 파이프라인을 정의하는 메서드입니다.

```swift
class UserListViewModel: RootViewModelType {
        
    override init() {
        super.init()
        
        store.set(
            state: [
                "items": [Item](),
                "images": [String](),
                "users": [User]()
            ],
            reducers: [
                "items": itemsReducer,
                "images": imagesReducer,            
                "users": usersReducer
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

위처럼 Redux 파이프라인을 구성할 수 있습니다. 위 코드에서 리듀서를 등록한 코드의 의미는 itemsReducer가 items 상태를 처리하는 리듀서임을 뜻합니다. 마찬가지로 imagesReducer는 images상태를, usersReducer는 users 상태를 처리합니다.

```swift
...
reducers: [
    "items": itemsReducer,
    "images": imagesReducer,            
    "users": usersReducer
    ],
...
```

따라서 아래처럼 초기 상태에 아무런 값이 없어도 됩니다. 각 리듀서가 자신이 맞는 상태를 처리하고 새로운 상태를 생성하기 때문입니다.

```swift
class UserListViewModel: RootViewModelType {
        
    override init() {
        super.init()
        
        store.set(
            state: [:],
            reducers: [
                "items": itemsReducer,
                "images": imagesReducer,            
                "users": usersReducer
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

리듀서가 해당 상태를 만들기 때문입니다.

Redux 파이프라인에서 미들웨어와 포스트웨어는 필요 없을 경우 등록하지 않아도 됩니다.

```swift
class UserListViewModel: RootViewModelType {
        
    override init() {
        super.init()
        
        store.set(
            state: [:],
            reducers: [
                "items": itemsReducer,
                "images": imagesReducer,            
                "users": usersReducer
            ])
    }
    ...
}
```