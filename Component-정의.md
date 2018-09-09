새로운 컴포넌트를 만드는 일은 아주 간단합니다. 커스텀 UIView를 만는 것과 동일합니다. UIView를 상속 받는 대신 UIViewComponent를 상속 받는 점만 다릅니다. 대부분의 UIViewComponent는 다른 하위 UIView를 포함하는 컨테이너 성격의 컴포넌트입니다. 아주 간단한 버튼 컴포넌트를 만들어 보겠습니다.

우선 `ButtonComponent.swift`로 파일을 만들고 UIViewComponent를 상속 받도록 합니다.

```swift
import ReactComponentKit
import RxCocoa
import RxSwift

class ButtonComponent: UIViewComponent {
}
```

내부에서 UIButton을 하위 UIView로 포함합니다. 

```swift
import ReactComponentKit
import RxCocoa
import RxSwift

class ButtonComponent: UIViewComponent {
        
    private lazy var button: UIButton = {
        let button = UIButton(type: .system)
        return button
    }()
    
}
```

위 코드에서 정의한 button을 레이아웃 배치합니다. setupView() 메서드를 재정의하여 button을 배치합니다.

```swift
import ReactComponentKit
import RxCocoa
import RxSwift

class ButtonComponent: UIViewComponent {
        
    private lazy var button: UIButton = {
        let button = UIButton(type: .system)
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

외부에서 버튼의 이름을 설정할 수 있게 `title`속성을 만들어 줍니다.

```swift
import ReactComponentKit
import RxCocoa
import RxSwift

class ButtonComponent: UIViewComponent {
        
    private lazy var button: UIButton = {
        let button = UIButton(type: .system)
        return button
    }()
        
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
    }
    
}
```

버튼을 터치하면 액션을 보낼 수 있도록 button에 핸들러를 설치합니다. 그리고 외부에서 터치시 처리할 핸들러 로직을 커스텀하게 작성할 수 있도록 ButtonAction이라는 이름으로 람다 타입을 정의합니다.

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

아주 간단한 ButtonComponent를 제작하였습니다. ButtonComponent를 아래와 같이 사용할 수 있습니다.

```swift
import UIKit
import ReactComponentKit

class UserCardComponent: UIViewComponent {
       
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
        
        addSubview(card)
        card.addSubview(updateButton)
        card.addSubview(deleteButton)
                
        updateButton.snp.makeConstraints { (make) in
            make.right.bottom.equalToSuperview().offset(-8)
            make.height.equalTo(30)
            make.width.equalTo(88)
        }
        
        deleteButton.snp.makeConstraints { (make) in
            make.right.equalTo(updateButton.snp.left).offset(-4)
            make.bottom.width.height.equalTo(updateButton)
        }
                
        updateButton.action = { [weak self] (sender) in
            guard let user = self?.user else { return }
            sender.dispatch(action: UpdateUserAction(user: user))
        }
        
        deleteButton.action = { [weak self] (sender) in
            guard let user = self?.user else { return }
            sender.dispatch(action: DeleteUserAction(user: user))
        }
    }    
}
```

ButtonComponent의 크기는 사용하는 쪽에서 AutoLayout을 사용하여 설정합니다.

## UIViewControllerComponent

ReactComponentKit은 UIViewComponent이외에 UIViewControllerComponent도 제공합니다. UIViewController에 하위 UIViewController를 컴포넌트로 추가할 수 있게 해 줍니다. 

제일 간단한 예제는 비동기 액션을 수행할 때 로딩 화면을 보여주거난 오류가 발생했을 때 보여줄 화면을 구현하는 것입니다. 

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

이렇게 정의한 컴포넌트는 Root UIViewController에서 아래처럼 사용할 수 있습니다.

```swift
import UIKit
import RxSwift
import RxCocoa
import SnapKit
import ReactComponentKit

class UserListViewController: UIViewController {
    ...
    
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
    ...
}
```

viewState에 맞게 UIViewControllerComponent를 추가하여 화면에 보여주거나 제거합니다.

UIViewControllerComponent를 꼭 View를 보여주기 위해 사용할 필요는 없습니다. 외부 시스템에서 전달되는 Notification을 전담하는 컴포넌트처럼 특정 로직을 담당하는 컴포넌트로 만들 수 있습니다. 마치 안드로이드에서 레이아웃파일 없이 Fragment를 사용하는 것과 동일합니다.
