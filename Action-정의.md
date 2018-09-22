Action은 Redux 파이프라인을 가동시키는 트리거입니다. ReactComponentKit의 모든 컴포넌트는 액션을 보내고 새로운 상태를 전달 받습니다. 

아래처럼 액션을 정의합니다.

```swift
import Foundation
import BKRedux

struct IncrementAction: Action {
    let payload: Int
    
    init(payload: Int = 1) {
        self.payload = payload
    }
}
```

Action 프로토콜은 단순한 마킹 프로토콜입니다. Action 프로토콜을 컨펌하는 타입이 액션 타입임을 마킹하는 것입니다. Store에 액션을 보낼 때 필요한 값을 같이 정의 할 수 있습니다.

[Counter](https://github.com/ReactComponentKit/Counter) 예제에서 만든 `IncrementAction`의 payload는 `CounterReducer`에서 아래처럼 사용됩니다.

```swift
import Foundation
import BKRedux
import RxSwift

func countReducer<S>(name: StateKeyPath<S>, state: StateValue?) -> (Action) -> Observable<(StateKeyPath<S>, StateValue?)> {
    return { action in
        guard let prevState = state as? Int else { return Observable.just((name, 0)) }
        
        var newState = prevState
        
        switch action {
        case let increment as IncrementAction:
            newState += increment.payload
            ...
        }
        
        return Observable.just((name, newState))
        
    }
}
```

[EmojiCollection](https://github.com/ReactComponentKit/EmojiCollection) 예제에서는 아래처럼 3가지 액션을 정의했습니다.

#### AddEmojiAction

```swift
import Foundation
import BKRedux

struct AddEmojiAction: Action {
    let section: Int
    let emoji: String
}
```

#### RemoveEmojiAction

```swift
import Foundation
import BKRedux

struct RemoveEmojiAction: Action {
    let section: Int
    let index: Int
}
```

#### ShuffleEmojiAction

```swift
import Foundation
import BKRedux

struct ShuffleEmojiAction: Action {
    
}
```

[UserList](https://github.com/ReactComponentKit/UserList) 예제에서는 아래처럼 4가지 액션을 정의했습니다.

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

#### LoadUsersAction

```swift
import BKRedux

struct LoadUsersAction: Action {
    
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