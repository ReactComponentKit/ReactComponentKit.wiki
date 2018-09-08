컴포넌트는 앞서 정의한 액션을 dispatch(action:) 메서드를 통해 전달합니다. 컴포넌트에서 전달한 액션은 RootViewModelType인 ViewModel을 거쳐 Store에 전달됩니다. ReactComponentKit은 컴포넌트와 ViewModel 그리고 Store와 디펜던시를 없애기 위해 액션 전달 방법으로 [BKEventBus](https://github.com/ReactComponentKit/BKEventBus)를 내부에서 사용합니다. 

Component 인스턴스를 생성할 때 아래처럼 Token을 전달해 줘야 합니다. Token은 RootViewModelType인 ViewModel이 가지고 있습니다. 

```swift
    ...
    private lazy var countLabel: CountLabelComponent = {
        return CountLabelComponent(token: viewModel.token)
    }()
    ...
```

Token의 역할은 아주 간단합니다. 같은 Token을 가지고 있는 객체들끼리만 EventBus를 통해 메시지를 주고 받을 수 있게 하는 것입니다. 컴포넌트에서 아래처럼 dispatch(action:) 메서드를 사용해 액션을 보낼 수 있습니다.

```swift
import ReactComponentKit
import RxSwift
import RxCocoa

class IncrementButtonComponent: UIViewComponent {
    
    private let disposeBag = DisposeBag()
    private lazy var button: UIButton = {
        let button = UIButton(type: .system)
        button.frame = .zero
        button.setTitle("+", for: [])
        button.titleLabel?.font = UIFont.boldSystemFont(ofSize: 30)

        button.rx.tap.map { IncrementAction(payload: 1) }.bind(onNext: dispatch).disposed(by: disposeBag)
        
        return button
    }()
    
    override func setupView() {
        addSubview(button)
        button.snp.makeConstraints { (make) in
            make.edges.equalToSuperview()
        }
    }
}
```

좀 더 범용적인 ButtonComponent를 만들 때는 ButtonComponent를 사용하는 쪽에서 직접 액션을 보낼 수 있는게 더 나을 것 같습니다. 이를 위해서 ButtonAction 타입을 정의합니다. 좀 더 범용적으로 ComponentAction으로 지어도 될 것 같습니다. 하지만 여기서는 ButtonAction으로 만들어 보겠습니다.

```swift
typealias ButtonAction = (ButtonComponent) -> Swift.Void
```

ButtonAction을 사용해 아래처럼 좀 더 범용적인 ButtonComponent를 정의합니다.(이 예제는 아주 간단한 버튼 컴포넌트입니다.)

```swift
import ReactComponentKit
import RxCocoa
import RxSwift

class ButtonComponent: UIViewComponent {
    
    private let disposeBag = DisposeBag()
    
    private lazy var button: UIButton = {
        let button = UIButton(type: .system)
        return button
    }()
    
    
    typealias ButtonAction = (ButtonComponent) -> Swift.Void
    var action: ButtonAction? = nil
    
    var title: String? {
        get {
            return button.title(for: [])
        }
        
        set {
            button.setTitle(newValue, for: [])
        }
    }
    
    override func setupView() {
        addSubview(button)
        button.snp.makeConstraints { (make) in
            make.edges.equalToSuperview()
        }
        
        button.rx.tap.subscribe(onNext: { [weak self] in
            guard let strongSelf = self else { return }
            strongSelf.action?(strongSelf)
        }).disposed(by: disposeBag)
    }
    
}
```

이제 위 ButtonComponent를 사용해 봅시다.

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
    
    override func setupView() {
        
        ...        
        
        updateButton.action = { [weak self] (sender) in
            guard let user = self?.user else { return }
            sender.dispatch(action: UpdateUserAction(user: user))
        }
        
        deleteButton.action = { [weak self] (sender) in
            guard let user = self?.user else { return }
            sender.dispatch(action: DeleteUserAction(user: user))
        }
    }
    ...    
}
```

ButtonComponent를 사용하는 UserCardComponent에서 ButtonComponent의 action을 정의해 자신에게 맞는 Action을 전달합니다. 

이렇게 전달한 액션은 RootViewModelType인 ViewModel을 거쳐 Store에 전달됩니다. 이 때 액션은 Store에 전달되기 전에 beforeDispatch(action:) 메서드를 거치게 됩니다. 이 메서드에서 특정 액션이 Store에 전달되기 전에 필요한 작업을 할 수 있습니다. [UserList](https://github.com/ReactComponentKit/UserList) 예제에서 [UserListViewModel.swift](https://github.com/ReactComponentKit/UserList/blob/master/UserListApp/UserListApp/UserListViewModel.swift)를 보면 beforeDispatch(action:) 메서드 사용 예제를 볼 수 있습니다. 

```swift
override func beforeDispatch(action: Action) {
    switch action {
    case is LoadUsersAction:
        rx_viewState.accept(.loading)
    case is AddNewUserAction, is DeleteUserAction, is UpdateUserAction:
        rx_viewState.accept(.requesting)
    default:
        break
    }
}
```

가장 간단한 쓰임새로 비동기액션을 실행할 때 화면을 로딩화면으로 변경해 놓는 것입니다. beforeDispatch(action:)을 통과한 액션은 이제 Redux 파이프라인이 작동하도록 트리거합니다. 즉, 미들웨어부터 리듀스, 포스트웨어가 작동하기 시작합니다.