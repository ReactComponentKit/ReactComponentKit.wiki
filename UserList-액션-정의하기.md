UserList예제에서는 사용자 목록 불러오기, 추가하기, 업데이트하기 그리고 삭제하기 액션이 필요합니다.

 * LoadUsersAction
 * AddNewUserAction
 * UpdateUserAction
 * DeleteUserAction

 각 액션을 정의해 봅시다.
 
#### LoadUsersAction

```swift
import BKRedux

struct LoadUsersAction: Action {
    
}
```

#### AddNewUserAction

```swift
import BKRedux

struct AddNewUserAction: Action {
    let user: User
    
    init(user: User) {
        self.user = user
    }
}
```

#### UpdateUserAction

```swift
import BKRedux

struct UpdateUserAction: Action { 
    let user: User
    
    init(user: User) {
        self.user = user
    }
}
```

#### DeleteUserAction

```swift
import BKRedux

struct DeleteUserAction: Action {
    let user: User
    
    init(user: User) {
        self.user = user
    }
}
```

각 액션의 코드는 대동소이합니다. LoadUsersAction을 제외하고는 특정유저를 지칭하는 user 페이로드를 가지고 있습니다. 리듀서에서 API를 호출할 때 user페이로드가 사용됩니다.