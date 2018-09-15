<div align="center">
<img src="https://raw.githubusercontent.com/ReactComponentKit/EmojiCollection/master/art/shot.png" />
</div>

위 화면은 컴포넌트 4개를 사용하여 만들었습니다. 그 중 3개를 만들어볼 것입니다. 나머지 한 개는 ReactComponentKit이 제공하는 컴포넌트입니다.

 1. UICollectionViewComponent
 2. ButtonComponent
 3. EmojiSectionHeaderComponent
 4. EmojiBoxComponent

UICollectionViewComponent는 ReactComponentKit이 제공하는 컴포넌트로 UICollectionView를 사용하고자 할 때 사용합니다. 
 
## ButtonComponent
 
ButtonComponent는 `Add`, `Remove`, `Shuffle` 버튼을 만들 때 사용합니다. 버튼을 감싼 컴포넌트입니다.
 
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

코드는 아주 간단합니다. ButtonComponent를 사용하는 외부에서 title을 설정할 수 있고 ButtonAction을 통해 버튼이 눌렸을 때 실행할 코드를 주입할 수 있습니다. 필요에 따라 ButtonComponent를 좀 더 다양한 기능을 갖도록 만들 수 있을 것 입니다.

## EmojiSectionHeaderComponent

EmojiSectionHeaderComponent는 UICollectionView에 섹션헤더를 표시하기 위해 사용하는 컴포넌트입니다.

```swift
import ReactComponentKit

class EmojiSectionHeaderComponent: UIViewComponent {
    private lazy var titleLabel: UILabel = {
        let label = UILabel(frame: .zero)
        label.layer.cornerRadius = 4
        label.numberOfLines = 1
        label.font = UIFont.boldSystemFont(ofSize: 12)
        label.textColor = UIColor.white
        label.backgroundColor = UIColor.black
        label.clipsToBounds = true
        return label
    }()
    
    override func setupView() {
        addSubview(titleLabel)
        titleLabel.snp.makeConstraints { (make) in
            make.left.top.equalToSuperview().offset(8)
            make.right.bottom.equalToSuperview().offset(-8)
        }
    }
    
    override func configure<Item>(item: Item) {
        guard let headerModel = item as? EmojiSectionHeaderModel else { return }
        self.titleLabel.text = headerModel.title
    }
}
```

섹션 제목을 표시하기 위한 `titleLabel`으 담는 것이 전부입니다.

## EmojiBoxComponent

EmojiBoxComponent는 이모지를 표시하는 컴포넌트입니다. UICollectionViewCell에 담기는 컴포넌트입니다.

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

emoji는 단순한 유니코드 문자이기 때문에 UILabel로 표시할 수 있습니다. 따라서 EmojiBoxComponent는 UILabel을 담는 단순한 컴포넌트입니다.