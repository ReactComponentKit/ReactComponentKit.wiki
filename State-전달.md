<div align="center">
<img src="https://raw.githubusercontent.com/ReactComponentKit/ReactComponentKit/master/art/ReactComponentKit.png" />
</div>

위 그림에서 Redux 파이프라인을 거쳐 생성된 새로운 상태는 Store에 전달(4)되고 다시 ViewModel로 전달(5)됩니다. ViewModel은 아래 메서드를 통해서 상태를 전달 받습니다.

```swift
override func on(newState: State) {
    ...
}
```

ViewModel은 새로운 상태를 (6)과정을 통해 컴포넌트에 전달해 줘야 합니다. ViewModel은 두 가지 방식으로 상태를 전달할 수 있습니다.

## Broadcast 방식

RootViewModelType은 상태를 컴포넌트로 전달할 수 있는 이벤트버스를 가지고 있습니다. `eventBus`를 사용해 같은 Token을 소유한 모든 컴포넌트에 새로운 상태를 전달할 수 있습니다. Token에 대한 자세한 내용은 [Action 전달](https://github.com/ReactComponentKit/ReactComponentKit/wiki/Action-%EC%A0%84%EB%8B%AC)을 참고합니다.

```swift
override func on(newState: State) {
    // 컴포넌트에게 새로운 상태를 전달함
    eventBus.post(event: .on(state: newState))
}
```

## 직접 전달 방식

상태를 직접 전달할 수도 있습니다. UITableViewComponent나 UICollectionViewComponent 를 사용할 때 직접 상태를 전달하는 것이 좋습니다. TableView나 CollectionView 내에서 쓰이는 컴포넌트는 Cell의 라이프사이클에 따라 상태를 전달하는 것이 더 나은 방법이기 때문입니다.

[UserList](https://github.com/ReactComponentKit/UserList) 예제에서 [UserListViewModel.swift](https://github.com/ReactComponentKit/UserList/blob/master/UserListApp/UserListApp/UserListViewModel.swift) 구현 코드를 살펴봅시다.

```swift
struct UserListState: State {
    var users: [User] = []
    var sections: [DefaultSectionModel] = []
    var error: (Error, Action)? = nil
}

class UserListViewModel: RootViewModelType<UserListState> {
    
    ...
    
    let rx_sections =  BehaviorRelay<[DefaultSectionModel]>(value: [])
    
    ...
        
    override func on(newState: UserListState) {
        rx_sections.accept(newState.sections)
        ...
    }
    
    override func on(error: Error, action: Action) {
        rx_viewState.accept(.error)
    }
    ...    
}
```

`on(newState:)`로 전달받은 새로운 상태에서 section 모델을 rx_sections라는 RxSwift의 Subject에 값을 직접 주입합니다.

[UserListViewController.swift](https://github.com/ReactComponentKit/UserList/blob/master/UserListApp/UserListApp/UserListViewController.swift)에서 아래처럼 rx_sections를 통해 전달받은 값을 tableViewComponent에 전달합니다.

```swift
import UIKit
import RxSwift
import RxCocoa
import SnapKit
import ReactComponentKit

class UserListViewController: UIViewController {
    
    private let disposeBag = DisposeBag()
    private let viewModel = UserListViewModel()
        
    private lazy var adapter: UITableViewAdapter = {
        let adapter = UITableViewAdapter(tableViewComponent: self.tableViewComponent, useDiff: true)
        return adapter
    }()
    
    private lazy var tableViewComponent: UITableViewComponent = {
        let component = UITableViewComponent(token: self.viewModel.token, canOnlyDispatchAction: true)
        return component
    }()
    
    ...
    
    override func viewDidLoad() {
        ...
        
        viewModel.rx_sections.asDriver()
            .drive(onNext: { [weak self] (sections) in
                guard let strongSelf = self else { return }
                strongSelf.adapter.set(sections: sections)
            })
            .disposed(by: disposeBag)
        
        ...
        
    }
    ...    
}

extension UserListViewController {
    fileprivate func setupTableViewComponent() {
        tableViewComponent.register(component: UserCardComponent.self)
        tableViewComponent.adapter = adapter
        tableViewComponent.tableView.refreshControl = refreshControl
    }
}
```

UITableViewComponent에 등록된 `UserCardComponent`가 생성되거나 재사용될 때 아래의 configure(item:) 메서드가 호출됩니다.

```swift
import UIKit
import ReactComponentKit

class UserCardComponent: UIViewComponent {
    
    private var user: User? = nil
    
    ...
        
    override func configure<Item>(item: Item) {
        guard let userItem = item as? UserItemModel else { return }
        self.user = userItem.user
        
        nameLabel.text = userItem.user.name
        usernameLabel.text = userItem.user.username
        emailLabel.text = userItem.user.email
        phoneLabel.text = userItem.user.phone
    }
}
```

이 내부에서 하위 컴포넌트에 직접 상태를 전달해 주면 됩니다.


## canOnlyDispatchAction

컴포넌트를 생성하여 사용할 때 `canOnlyDispatchAction`값을 설정할 수 있습니다. 컴포넌트 중에는 상태를 이벤트버스를 통해서 전달받지 않고 직접 전달 받고 싶거나 아예 상태가 없는 컴포넌트가 있을 수 있습니다. 그럴 경우 canOnlyDispatchAction를 true로 설정하면 해당 컴포넌트는 `on(newState:)`를 통해서 새로운 상태를 전달받지 않습니다.

[UserCardComponent.swift](https://github.com/ReactComponentKit/UserList/blob/master/UserListApp/UserListApp/Component/UserCardComponent.swift)에서 ButtonComponent를 생성할 때 canOnlyDispatchAction를 true로 설정했습니다. 이 예제에서 작성한 버튼컴포넌트는 상태가 없는 컴포넌트이고 버튼 클릭 이벤트만 액션으로 Dispatch하기 때문입니다.

```swift
import UIKit
import ReactComponentKit

class UserCardComponent: UIViewComponent {
    
    ...
        
    private lazy var updateButton: ButtonComponent = {
        let button = ButtonComponent(token: self.token, canOnlyDispatchAction: true)
        button.title = "UPDATE"
        button.layer.cornerRadius = 8
        button.backgroundColor = .yellow
        return button
    }()
    
    private lazy var deleteButton: ButtonComponent = {
        let button = ButtonComponent(token: self.token, canOnlyDispatchAction: true)
        button.title = "DELETE"
        button.layer.cornerRadius = 8
        button.backgroundColor = UIColor.red.withAlphaComponent(0.5)
        return button
    }()
    
    ...
    
}
```