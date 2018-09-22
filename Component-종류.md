ReactComponentKit은 4종류의 컴포넌트를 제공합니다.

* [UIViewComponent](https://github.com/ReactComponentKit/ReactComponentKit/wiki/Component-%EC%A2%85%EB%A5%98#uiviewcomponent)
* [UITableViewComponent](https://github.com/ReactComponentKit/ReactComponentKit/wiki/Component-%EC%A2%85%EB%A5%98#uitableviewcomponent)
* [UICollectionViewComponent](https://github.com/ReactComponentKit/ReactComponentKit/wiki/Component-%EC%A2%85%EB%A5%98#uicollectionviewcomponent)
* [UIViewControllerComponent](https://github.com/ReactComponentKit/ReactComponentKit/wiki/Component-%EC%A2%85%EB%A5%98#uiviewcontrollercomponent)

## UIViewComponent
![](https://raw.githubusercontent.com/ReactComponentKit/ReactComponentKit/master/art/UIViewComponent.png)

`UIViewComponent` 는 `UIView`를 상속한 단순한 View입니다. 

UIViewComponent는 ReactComponentKit에서 최소 단위 컴포넌트입니다. UIViewComponent에서는 여러 자식 뷰를 레이아웃(배치)하고 관리합니다. 그리고 버튼, 뷰 클릭과 같이 특정 이벤트에 반응하여 적절한 Action을 Dispatch 합니다. 또한 Store의 Redux 파이프라인을 거친 새로운 상태도 받습니다. 

아래는 [Counter](https://github.com/ReactComponentKit/Counter/) 예제에서 작성한 [CountLabelComponent](https://github.com/ReactComponentKit/Counter/blob/master/CounterApp/CounterApp/Components/CountLabelComponent.swift) 구현 코드입니다.

```swift
import Foundation
import BKRedux
import ReactComponentKit
import SnapKit

class CountLabelComponent: UIViewComponent {
    
    private lazy var label: UILabel = {
        let label = UILabel(frame: .zero)
        label.font = UIFont.boldSystemFont(ofSize: 40)
        label.textColor = UIColor.black
        label.text = "0"
        label.textAlignment = .center
        return label
    }()
    
    override var contentSize: CGSize {
        return label.intrinsicContentSize
    }
    
    override func setupView() {
        addSubview(label)
        label.snp.makeConstraints { (make) in
            make.edges.equalToSuperview()
        }
    }
    
    override func on(state: State) {
        guard let countState = state as? CounterState else { return }
        label.text = String(countState.count)
    }
}
```

UILabel인 자식뷰를 배치하고 `on(state:)` 메서드를 통해 새로운 상태를 전달 받는 것을 확인할 수 있습니다. 다양한 컴포넌트를 만드는 방법은 차후에 예제를 만드는 튜토리얼에서 다루겠습니다.

## UITableViewComponent
![](https://raw.githubusercontent.com/ReactComponentKit/ReactComponentKit/master/art/UITableViewComponent.png)

UITableViewComponent는 UITableView를 포함하고 있는 UIViewComponent입니다. UITableViewAdapter에서 TableView의 Delegate와 DataSource를 위임합니다. UITableViewAdapter를 상속하여 원하는 기능을 추가로 위임할 수 있습니다. TableViewComponentCell이 내부에서 UIViewComponent를 담아 사용하기 때문에 이전에 만든 여러 컴포넌트를 TableView에도 그대로 사용할 수 있습니다. 

## UICollectionViewComponent
![](https://raw.githubusercontent.com/ReactComponentKit/ReactComponentKit/master/art/UICollectionViewComponent.png)

UICollectionViewComponent도 UICollectionView를 포함하고 있는 UIViewComponent입니다. UICollectionViewAdapter에서 CollectionView의 Delegate와 DataSource를 위임합니다. UICollectionViewAdapter를 상속하여 원하는 기능을 추가로 위임할 수 있습니다. CollectionViewComponentCell이 내부에서 UIViewComponent를 담아 사용하기 때문에 이전에 만든 여러 컴포넌트를 CollectionView에도 그대로 사용할 수 있습니다. 

다만 UITableViewComponent나 UICollectionViewComponent 에 쓰이는 컴포넌트는 신규 상태를 `on(state:)`로 전달받지 않습니다. 그 대신 컬렉션뷰가 셀을 핸들링하는 방식에 따라 셀이 만들어지거나 재사용될 때 상태가 전달됩니다. 아래는 [EmojiCollection](https://github.com/ReactComponentKit/EmojiCollection)에서 제작한 EmojiBoxComponent입니다. 

```swift
import ReactComponentKit

class EmojiBoxComponent: UIViewComponent {
    
    private var label: UILabel = {
        let label = UILabel(frame: .zero)
        label.layer.cornerRadius = 14
        label.clipsToBounds = true
        label.backgroundColor = UIColor.darkGray
        label.textAlignment = .center
        return label
    }()
    
    override func setupView() {
        addSubview(label)
        label.snp.makeConstraints { (make) in
            make.edges.equalToSuperview()
        }
    }
    
    override func configure<Item>(item: Item) {
        guard let emojiModel = item as? EmojiBoxModel else { return }
        label.text = emojiModel.emoji
    }
    
}
```

`on(state:)` 대신에 `configure<Item>(item:)`를 통해 상태값을 전달 받습니다. 만약 Raw UIView에서도 컴포넌트로 쓰이고 TableView나 CollectionView에도 동시에 사용되는 컴포넌트를 제작할 경우에는 두 개 메서드를 모두 구현해야 합니다. 아래처럼 컴포넌트에 쓰일 실제적인 상태를 Item에 담는 것이 좋습니다. 그리고 컴포넌트에 상태를 반영하는 함수는 하나로 만드는 것이 좋습니다.

```swift
    ...
    override func on(state: State) {
        guard let emojiCollectionState = state as? EmojiCollectionState else { return }
        apply(emoji: emojiCollectionState.emoji)
    }
    override func configure<Item>(item: Item) {
        guard let emojiModel = item as? EmojiBoxModel else { return }
        apply(emoji: emojiModel.emoji)
    }
    private func apply(emoji: String) {
        label.text = emoji
    }
    ...
```

자세한 내용은 추후에 예제를 만들면서 다루겠습니다.

## UIViewControllerComponent
![](https://raw.githubusercontent.com/ReactComponentKit/ReactComponentKit/master/art/UIViewControllerComponent.png)

ReactComponentKit은 UIViewController도 컨테이너 컴포넌트로 정의합니다. 따라서 UIViewControllerComponent도 `dispatch(action:)` 으로 Action을 Dispatch할 수 있고 `on(state:)`를 통해서 새로운 상태를 전달 받을 수 있습니다. UIViewControllerComponent의 쓰임새는 매우 다양합니다.

![](https://raw.githubusercontent.com/ReactComponentKit/ReactComponentKit/master/art/UIViewControllerComponent2.png)

가장 간단한 쓰임새는 복잡한 화면을 레이어로 나누어 구성할 때 사용할 수 있습니다. 또는 UIViewControllerComponent의 뷰는 배경색이 투명이기 때문에 복잡한 로직을 나눌 때에도 사용할 수 있습니다.(안드로이드의 Fragment 쓰임새와 비슷합니다) 예를 들어, DataController를 만들거나 시스템으로부터 전달되는 Notification만을 전달받고 처리하는 SystemNotificationController 등을 컴포넌트로 만들어 필요할 때마다 UIViewController에 추가해 사용할 수 있습니다.

아래는 [UserList](https://github.com/ReactComponentKit/UserList) 예제에서 데이터를 로딩할 때와 오류가 발생했을 때 보여줄 화면을 UIViewControllerComponent로 구현해본 코드입니다.

```swift
import UIKit
import SnapKit
import ReactComponentKit
import MaterialActivityIndicator

class LoadingComponent: UIViewControllerComponent {
    private lazy var indicator: MaterialActivityIndicatorView = {
        let view = MaterialActivityIndicatorView()
        return view
    }()
    
    override func viewDidLoad() {
        super.viewDidLoad()
        view.backgroundColor = .white
        view.addSubview(indicator)
        indicator.snp.makeConstraints { (make) in
            make.center.equalToSuperview()
        }
        indicator.startAnimating()
    }
}
```

```swift
import UIKit
import RxSwift
import RxCocoa
import SnapKit
import ReactComponentKit
import FontAwesome_swift

class ErrorComponent: UIViewControllerComponent {
    
    private let disposeBag = DisposeBag()
    
    private lazy var errorLabel: UILabel = {
        let label = UILabel(frame: .zero)
        label.font = UIFont.fontAwesome(ofSize: 100, style: .solid)
        label.text = String.fontAwesomeIcon(name: .grinBeamSweat)
        return label
    }()
    
    
    private lazy var loadingButton: ButtonComponent = {
        let button = ButtonComponent(token: self.token, canOnlyDispatchAction: true)
        button.title = "RELOADING"
        button.layer.cornerRadius = 8
        button.backgroundColor = .white
        button.layer.borderColor = UIColor.red.cgColor
        button.layer.borderWidth = 1
        return button
    }()
    
    
    override func viewDidLoad() {
        view.backgroundColor = .white
        view.addSubview(errorLabel)
        view.addSubview(loadingButton)
        
        errorLabel.snp.makeConstraints { (make) in
            make.center.equalToSuperview()
        }
        
        loadingButton.snp.makeConstraints { (make) in
            make.top.equalTo(errorLabel.snp.bottom).offset(16)
            make.width.equalTo(120)
            make.height.equalTo(48)
            make.centerX.equalToSuperview()
        }
        
        loadingButton.action = { (sender) in
            sender.dispatch(action: LoadUsersAction())
        }
    }
}
```

Root UIViewController에서 필요에 따라 각 컴포넌트를 추가하여 사용합니다.

```swift
func applyViewState(viewState: ViewState) {
        
    UIApplication.shared.isNetworkActivityIndicatorVisible = false
    errorComponent.removeFromSuperViewController()
    loadingComponent.removeFromSuperViewController()
        
    switch viewState {
    case .loading:
        self.add(viewController: loadingComponent)
    case .list:
        break
    case .requesting:
        UIApplication.shared.isNetworkActivityIndicatorVisible = true
    case .error:
        self.add(viewController: errorComponent)
    }
}
```