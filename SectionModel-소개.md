ReactComponentKit은 UITableView와 UICollectionView를 쉽게 사용하기 위해 SectionModel 및 ItemModel을 정의하여 사용합니다. ReactComponentKit에서 새롭게 정의한 UIViewComponent를 UITableView와 UICollectionView에서도 쉽게 사용할 수 있습니다. 그리고 서로 다른 종류의 Cell도 아주 쉽게 사용할 수 있습니다.

#### SectionModel

SectionModel(이하 섹션모델)은 UITableView나 UICollectionView에서 하나의 섹션을 나타내는 모델입니다. 섹션모델은 아래와 같이 구성됩니다.

```
[섹션헤더]
 [아이템]
 [아이템]
 [아이템]
 ...
[섹션푸터]
```

위처럼 하나의 섹션을 정의하기 위해 SectionModel 프로토콜을 사용합니다. 이 프로토콜을 디폴트로 구현한 `DefaultSectionModel`클래스를 사용하면 위 내용을 아주 쉽게 표현할 수 있습니다. 

```swift
public class DefaultSectionModel: SectionModel {
    public var items: [ItemModel]
    
    public var header: SectionHeaderModel?
    public var footer: SectionFooterModel?
    
    public var inset: UIEdgeInsets = .zero
    public var minimumLineSpacing: CGFloat = 0
    public var minimumInteritemSpacing: CGFloat  = 0
    
    public required init(items: [ItemModel], header: SectionHeaderModel? = nil, footer: SectionFooterModel? = nil) {
        self.items = items
        self.header = header
        self.footer = footer
    }
}
```

`DefaultSectionModel`은 섹션헤더, 푸터 그리고 아이템들을 담을 수 있습니다. 그리고 섹션의 Inset과 컬렉션뷰에서 사용할 수 있는 줄간격 및 아이템 간격을 설정할 수 있습니다.

#### SectionHeaderModel, SectionFooterModel

SectionHeaderModel, SectionFooterModel은 섹션 헤더와 푸터를 표시하는 프로토콜입니다. 

```swift
import Foundation

public protocol SectionHeaderModel: UIViewComponentClassProvider, ContentSizeProvider {

}

public protocol SectionFooterModel: UIViewComponentClassProvider, ContentSizeProvider {

}
```

어떤 UIViewComponent를 사용할지와 크기 정보를 제공합니다. 아래는 [EmojiCollection](https://github.com/ReactComponentKit/EmojiCollection)예제에서 SectionHeaderModel을 사용하는 코드입니다.

```swift
import ReactComponentKit

struct EmojiSectionHeaderModel: SectionHeaderModel {
    
    var componentClass: UIViewComponent.Type {
        return EmojiSectionHeaderComponent.self
    }
    
    var contentSize: CGSize {
        return CGSize(width: UIScreen.main.bounds.width, height: 36)
    }
    
    let title: String
    
    init(title: String) {
        self.title = title
    }
}
```

사용할 UIViewComponent는 EmojiSectionHeaderComponent이고 크기는 화면 폭에 높이 36포인트임을 설정했습니다.

#### ItemModel

ItemModel(이하 아이템모델)은 섹션모델에 담기는 아이템을 나타내는 모델입니다. ItemModel도 아주 간단합니다.

```swift
import Foundation
import BKEventBus

public protocol ItemModel: UIViewComponentClassProvider, ContentSizeProvider {
    // HashValue for using diff algorithms.
    var id: Int { get }
}
```

섹션헤더모델 및 푸터모델과 다른 점은 id값을 제공해야 한다는 점입니다. 이는 UITableView와 UICollectionView에서 Diff알고리즘을 사용하기 위해서 필요합니다. 

[EmojiCollection](https://github.com/ReactComponentKit/EmojiCollection)예제에서 정의한 ItemModel은 아래와 같습니다.

```swift
import ReactComponentKit

struct EmojiBoxModel: ItemModel {
    
    var id: Int {
        return emoji.hashValue
    }
    
    var componentClass: UIViewComponent.Type {
        return EmojiBoxComponent.self
    }
    
    var contentSize: CGSize {
        return CGSize(width: 36, height: 36)
    }
    
    let emoji: String
    
    init(emoji: String) {
        self.emoji = emoji
    }
}
```

아이템모델의 뷰로 어떤 UIViewComponent를 사용할지 정하고 크기를 설정하였습니다. 그리고 diff 를 위하여 id값을 정의했습니다. 

여러 타입의 ItemModel을 정의하여 사용하면 하나의 섹션 내에서 서로 다른 뷰를 가진 셀을 쉽게 사용할 수 있습니다.

#### SectionModel 만들고 사용하기

ReactComponentKit에서 섹션모델은 주로 Postware에서 만들어집니다. 아래는 [EmojiCollection](https://github.com/ReactComponentKit/EmojiCollection)예제에서 섹션모델을 만드는 Postware입니다.

```swift
import BKRedux
import ReactComponentKit

func makeEmojiSectionModel(state: [String:State], action: Action) -> [String:State] {
    guard let emojiGroupList = state["emoji"] as? [[String]] else { return state }
    
    let sections = emojiGroupList.enumerated().map { (groupIndex, emojiGroup) -> DefaultSectionModel in
        
        let emojiBoxModels = emojiGroup.map({ (emoji) -> EmojiBoxModel in
            EmojiBoxModel(emoji: emoji)
        })
        
        let section = DefaultSectionModel(items: emojiBoxModels, header: EmojiSectionHeaderModel(title: "  Emoji Section \(groupIndex)"), footer: nil)
        section.minimumInteritemSpacing = 0
        section.minimumLineSpacing = 2
        section.inset = UIEdgeInsetsMake(0, 8, 0, 8)
        return section
        
    }
    
    var newState = state
    newState["sections"] = sections
    return newState
}
```

위 코드는 3개의 섹션으로 이뤄진 섹션모델그룹을 만들고 있습니다. 이렇게 만들어진 섹션모델은 아래와 같이 UITableView 또는 UICollectionView의 Adapter(DataSource + Delegate)에 할당하면 셀이 화면에 노출됩니다.

```swift
import UIKit
import RxSwift
import RxCocoa
import SnapKit
import ReactComponentKit


class EmojiCollectionViewController: UIViewController {
    
    private let disposeBag = DisposeBag()
    private let viewModel = EmojiCollectionViewModel()
    
    
    private lazy var emojiCollectionView: UICollectionViewComponent = {
        let collectionView = UICollectionViewComponent(token: viewModel.token)
        return collectionView
    }()
    
    private lazy var adapter: UICollectionViewAdapter = {
        let adapter = UICollectionViewAdapter(collectionViewComponent: self.emojiCollectionView, useDiff: true)
        return adapter
    }()

    override func viewDidLoad() {
        super.viewDidLoad()
        self.view.addSubview(emojiCollectionView)
        
        emojiCollectionView.snp.makeConstraints { (make) in
            make.top.equalTo(stackView.snp.bottom)
            make.left.right.bottom.equalToSuperview()
        }

        setupEmojiCollectionView()
        
        viewModel.rx_sections.asDriver()
            .drive(onNext: { [weak self] (sections) in
                guard let strongSelf = self else { return }
                strongSelf.adapter.set(sections: sections)
            })
            .disposed(by: disposeBag)
    }

}

extension EmojiCollectionViewController {
    fileprivate func setupEmojiCollectionView() {
        emojiCollectionView.register(component: EmojiSectionHeaderComponent.self, viewType: .header)
        emojiCollectionView.register(component: EmojiBoxComponent.self)
        emojiCollectionView.adapter = adapter
    }
}
```

#### 컴포넌트 등록하기

UITableView나 UICollectionView에서 사용할 UIViewComponent는 위 코드의 `setupEmojiCollectionView()`처럼 반드시 UITableView나 UICollectionView에 등록해 줘야합니다.

#### 셀의 크기

ReactComponentKit에서 셀의 크기는 섹션모델 및 아이템모델의 contentSize를 통해서 설정됩니다. 단 UITableView는 섹션모델 및 아이템 모델에 정의한 contentSize를 사용하지 않고 UIViewComponent에서 재정의할 수 있는 contentSize를 사용할 수 있습니다. 텍스트가 많거나 높이가 유동적인 셀을 만들어야 할 때 사용하면 유용합니다.

아래는 [ReactComponentKitApp]() 예제에서 만든 [SectionHeaderComponent.swift]()코드입니다. 

```swift
import UIKit
import BKRedux
import BKEventBus
import SnapKit

class TodoSectionComponent: UIViewComponent {
    
    private lazy var label: UILabel = {
        let label = UILabel(frame: .zero)
        label.numberOfLines = 1
        label.backgroundColor = .clear
        label.font = UIFont.boldSystemFont(ofSize: 8)
        return label
    }()
    
    override var contentSize: CGSize {
        return CGSize(width: label.intrinsicContentSize.width, height: label.intrinsicContentSize.height + 8)
    }
    
    override func setupView() {
        self.addSubview(label)
        label.snp.makeConstraints { (make) in
            make.edges.equalToSuperview()
        }
        self.backgroundColor = UIColor.brown
    }
    
    override func on(state: [String:State]?) {
        guard let text = state?["sectionTitle"] as? String else { return }
        label.text = text
    }
    
    override func configure<Item>(item: Item) {
        if let sectionHeader = item as? TodoSectionHeaderModel {
            label.text = sectionHeader.title
        } else if let sectionFooter = item as? TodoSectionFooterModel {
            label.text = sectionFooter.title
        }
    }
}
```

label의 크기에 따라 컴포넌트의 크기를 설정하도록 구현 되어 있습니다. 만약 섹션모델 및 아이템모델에서 정의한 크기를 무조건 사용하도록 설정하려면 `UITableViewAdapter`를 생성할 때 `useComponentContentSize` 인자값을 false로 설정하면 됩니다.

