UserList 포스트웨어는 사용자목록을 섹션모델로 만드는 것입니다. 

```swift
import BKRedux
import ReactComponentKit

func makeUserListSectionModel(state: [String:State], action: Action) -> [String:State] {
    guard let userList = state["users"] as? [User] else { return state }
    
    let userItemModelList = userList.map(UserItemModel.init)
    let section = DefaultSectionModel(items: userItemModelList)
    
    var newState = state
    newState["sections"] = [section]
    return newState
}
```

`users`상태인 [User]를 DefaultSectionModel로 변환하여 `sections`상태를 만듭니다.