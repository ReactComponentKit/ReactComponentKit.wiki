이제 UserList를 만들기 위해 필요한 모든 작업을 끝냈습니다. 다면 최종 상태를 컴포넌트에 전달해야만 화면에 컴포넌트가 그려지고 액션을 전달할 수 있을 것입니다. 이를 위해서 RootViewModeType인 UserListViewModel을 다시 살펴봅시다.

```swift
override func on(newState: UserListState) {
    rx_sections.accept(newState.sections)
    rx_viewState.accept(.list)
}

override func on(error: Error, action: Action) {
    rx_viewState.accept(.error)
}
```

API요청이 성공하면 `sections`상태를 받아 `rx_sections`로 전달하고 ViewState를 `.list`로 변경합니다. 만약 오류가 발생하며 ViewState를 `.error`로 변경합니다. 

위 코드에서 `func on(error: Error, action: Action)`는 리덕스 파이프라인을 통과하면서 상태에 `error`상태가 생기면 호출됩니다. API호출 후 실패할 경우 관련 Error와 Action이 전달됩니다. Action에 따라 오류와 관련된 뷰를 보여줄지 말지를 선택할 수 있습니다. 

아래는 UserList앱의 실행 모습입니다. 중간쯤에 인터넷 끊김을 시뮬레이션하여 오류컴포넌트가 화면에 출력되는 것을 확인할 수 있습니다.  

<div align="center">
<img src="https://raw.githubusercontent.com/ReactComponentKit/UserList/master/art/video.gif" />
</div>

참고로 아래는 UserListViewModel의 전체 코드입니다.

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
    
    override func on(newState: UserListState) {
        rx_sections.accept(newState.sections)
        rx_viewState.accept(.list)
    }
    
    override func on(error: Error, action: Action) {
        rx_viewState.accept(.error)
    }
    
    
    func newUser() -> User {
        var id: Int = 0
        if let userListState = store.state as? UserListState {
            id = userListState.users.count + 1
        }
        
        let name = "\(Faker().name.firstName()) \(Faker().name.lastName())"
        let username = Faker().name.name()
        let email = Faker().internet.email()
        let phone = Faker().phoneNumber.phoneNumber()
        return User(id: id, name: name, username: username, email: email, phone: phone)
    }
}
```