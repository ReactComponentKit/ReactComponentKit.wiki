State프로토콜을 구현하여 UserListState를 정의합니다.

```swift
struct UserListState: State {
    var users: [User] = []
    var sections: [DefaultSectionModel] = []
    var error: (Error, Action)? = nil
}
```

RootViewModelType인 UserListViewModel을 정의하고 UserListState와 연결합니다.

```swift
import RxSwift
import RxCocoa
import BKRedux
import ReactComponentKit
import Fakery

enum ViewState {
    case loading
    case requesting
    case list
    case error
}

struct UserListState: State {
    var users: [User] = []
    var sections: [DefaultSectionModel] = []
    var error: (Error, Action)? = nil
}

class UserListViewModel: RootViewModelType<UserListState> {
    
    let rx_viewState = BehaviorRelay<ViewState>(value: .loading)
    let rx_sections =  BehaviorRelay<[DefaultSectionModel]>(value: [])
    
    override init() {
        super.init()
        
        store.set(
            initailState: UserListState(),
            reducers: [
                StateKeyPath(\UserListState.users): usersReducer
            ],
            postwares: [
                logToConsole,
                makeUserListSectionModel
            ])
    }
    
    override func beforeDispatch(action: Action) -> Action {
        switch action {
        case is LoadUsersAction:
            rx_viewState.accept(.loading)
        case is AddNewUserAction, is DeleteUserAction, is UpdateUserAction:
            rx_viewState.accept(.requesting)
        default:
            break
        }
        return action
    }
    ...
}
```

사용자목록만 가질 것이므로 [User]를 `users`상태로 정의합니다. ViewState enum은 API로딩, 요청, 목록 그리고 오류 상황일 때 보여줄 뷰 상태를 정의합니다. 이 예제에서는 액션이 Store로 전달되기 전에 거치는 beforeDispatch(action:) -> Action 메서드에서 뷰 상태를 설정합니다. 물론 뷰상태를 Redux파이프라인에서 정할 수도 있습니다. `beforeDispatch(action:) -> Action`에 대한 내용은 [Action 전달](https://github.com/ReactComponentKit/ReactComponentKit/wiki/Action-%EC%A0%84%EB%8B%AC) 문서를 참고합니다.
