UserList 포스트웨어는 사용자목록을 섹션모델로 만드는 것입니다. 

```swift
import RxSwift
import BKRedux
import ReactComponentKit

func makeUserListSectionModel(state: State, action: Action) -> Observable<(State)> {
    guard let userListState = state as? UserListState else { return .just(state) }
    
    let userItemModelList = userListState.users.map(UserItemModel.init)
    let section = DefaultSectionModel(items: userItemModelList)
    
    var newState = userListState
    newState.sections = [section]
    
    newState.sections.forEach { (sectionModel) in
        sectionModel.items.forEach({ (item) in
            print("[## item \(item)")
        })
    }
    return .just(newState)
}
```

`users`상태인 [User]를 DefaultSectionModel로 변환하여 `sections`상태를 만듭니다.