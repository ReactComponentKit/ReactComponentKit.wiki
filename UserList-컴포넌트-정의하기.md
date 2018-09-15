UserList에서는 컴포넌트 4개를 사용합니다. 

 * LoadingComponent
 * ErrorComponent
 * ButtonComponent
 * UserCardComponent

 ButtonComponent는 [EmojiCollection]()에서 정의한 버튼컴포넌트입니다. LoadingComponent 및 ErrorComponent는 UIViewControllerComponent로 앞서 정의한 ViewState가 .loading 및 .error일 때 화면에 노출됩니다. UserCardComponent는 UITableViewCell이 사용할 UIViewComponent입니다.
 

#### LoadingComponent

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

#### ErrorComponent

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

ErrorComponent는 RELOADING버튼을 가지고 있습니다. 해당 버튼을 누를 때 LoadUserAction을 스토어에 보냅니다.

#### ButtonComponent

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

#### UserCardComponent

```swift
import UIKit
import ReactComponentKit

class UserCardComponent: UIViewComponent {
    
    private var user: User? = nil
    
    private lazy var card: UIView = {
        let view = UIView(frame: .zero)
        view.layer.cornerRadius = 8
        view.layer.shadowRadius = 1
        view.layer.shadowOpacity = 0.8
        view.layer.shadowColor = UIColor.black.cgColor
        view.layer.shadowOffset = CGSize(width: 0, height: 1)
        view.backgroundColor = .white
        return view
    }()
    
    private lazy var emojiLabel: UILabel = {
        let label = UILabel(frame: .zero)
        label.numberOfLines = 1
        label.backgroundColor = .red
        label.layer.cornerRadius = 8
        label.clipsToBounds = true
        label.textAlignment = .center
        label.text = "😘"
        label.font = UIFont.systemFont(ofSize: 77)
        return label
    }()
    
    private lazy var nameLabel: UILabel = {
        let label = UILabel(frame: .zero)
        label.numberOfLines = 1
        label.lineBreakMode = .byTruncatingTail
        return label
    }()
    
    private lazy var usernameLabel: UILabel = {
        let label = UILabel(frame: .zero)
        label.numberOfLines = 1
        label.font = UIFont.systemFont(ofSize: 10)
        return label
    }()
    
    private lazy var emailLabel: UILabel = {
        let label = UILabel(frame: .zero)
        label.numberOfLines = 1
        label.font = UIFont.systemFont(ofSize: 10)
        return label
    }()
    
    private lazy var phoneLabel: UILabel = {
        let label = UILabel(frame: .zero)
        label.numberOfLines = 1
        label.font = UIFont.systemFont(ofSize: 10)
        return label
    }()
    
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
        card.addSubview(emojiLabel)
        card.addSubview(nameLabel)
        card.addSubview(usernameLabel)
        card.addSubview(emailLabel)
        card.addSubview(phoneLabel)
        card.addSubview(updateButton)
        card.addSubview(deleteButton)
        
        card.snp.makeConstraints { (make) in
            make.left.top.equalToSuperview().offset(8)
            make.right.bottom.equalToSuperview().offset(-8)
        }
        
        emojiLabel.snp.makeConstraints { (make) in
            make.width.height.equalTo(125)
            make.left.equalToSuperview().offset(8)
            make.centerY.equalToSuperview()
        }
        
        nameLabel.snp.makeConstraints { (make) in
            make.left.equalTo(emojiLabel.snp.right).offset(8)
            make.right.equalToSuperview().offset(-8)
            make.top.equalTo(emojiLabel).offset(8)
        }
        
        usernameLabel.snp.makeConstraints { (make) in
            make.left.equalTo(nameLabel)
            make.top.equalTo(nameLabel.snp.bottom).offset(8)
        }
        
        emailLabel.snp.makeConstraints { (make) in
            make.left.equalTo(nameLabel)
            make.top.equalTo(usernameLabel.snp.bottom).offset(8)
        }
        
        phoneLabel.snp.makeConstraints { (make) in
            make.left.equalTo(nameLabel)
            make.top.equalTo(emailLabel.snp.bottom).offset(8)
        }
        
        updateButton.snp.makeConstraints { (make) in
            make.right.bottom.equalToSuperview().offset(-8)
            make.height.equalTo(30)
            make.width.equalTo(88)
        }
        
        deleteButton.snp.makeConstraints { (make) in
            make.right.equalTo(updateButton.snp.left).offset(-4)
            make.bottom.width.height.equalTo(updateButton)
        }
        
        self.backgroundColor = .clear
        
        
        updateButton.action = { [weak self] (sender) in
            guard let user = self?.user else { return }
            sender.dispatch(action: UpdateUserAction(user: user))
        }
        
        deleteButton.action = { [weak self] (sender) in
            guard let user = self?.user else { return }
            sender.dispatch(action: DeleteUserAction(user: user))
        }
    }
    
    override var contentSize: CGSize {
        return CGSize(width: UIScreen.main.bounds.width, height: 160)
    }
    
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

UserCardComponent가 약간 복잡해 보입니다. 그러나 컴포넌트를 화면에 배치하고 업데이트 및 삭제 버튼을 누를 경우 액션을 스토어에 보내는 것과 UserItemModel을 주입 받아 화면을 업데이트 하는 코드가 전부입니다.