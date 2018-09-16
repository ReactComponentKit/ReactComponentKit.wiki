앞서 정의한 UserCardComponent와 UITableViewCell을 연결하기 위해서 섹션모델을 정의합니다. 정확하게는 섹션모델에 속하는 아이템모델을 정의합니다.

```swift
import ReactComponentKit

struct UserItemModel: ItemModel {
    var id: Int {
        return user.hashValue
    }
    
    var componentClass: UIViewComponent.Type {
        return UserCardComponent.self
    }
    
    var contentSize: CGSize {
        // Use Components ContentSize
        // Currently, only support UITableViewComponent's cell
        return CGSize.zero
    }
    
    let user: User
    init(user: User) {
        self.user = user
    }
}
```

UserItemModel을 정의하여 UserCardComponent와 연결하였습니다. 한가지 주목할 내용은 conentSize입니다. 현재 UITableViewCell만 지원하는 내용으로 UIViewComponent에서 지정한 크기를 사용하여 UITableViewCell의 크기를 정할 수 있습니다. UIViewComponent가 동적 크기를 갖고 텍스트 등이 많을 때 유용하게 사용할 수 있습니다. 차후에 관련하여 예제를 만들어 보겠습니다.