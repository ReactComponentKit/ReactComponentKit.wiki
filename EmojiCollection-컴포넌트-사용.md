앞서 정의한 컴포넌트를 화면에 배치해 보겠습니다. UIViewConroller를 상속한 EmojiCollectionViewController를 생성합니다. 그리고 아래처럼 각 컴포넌트를 정의합니다.

```swift
import UIKit
import RxSwift
import RxCocoa
import SnapKit
import ReactComponentKit


class EmojiCollectionViewController: UIViewController {
    
    private let disposeBag = DisposeBag()
    private let viewModel = EmojiCollectionViewModel()
    
    private lazy var addEmojiButton: ButtonComponent = {
        let button = ButtonComponent(token: viewModel.token, canOnlyDispatchAction: true)
        button.title = "Add"
        button.action = { sender in
            if let emoji = EmojiHelper.emoji() {
                sender.dispatch(action: AddEmojiAction(section: Int(arc4random()%3), emoji: emoji))
            }
        }
        return button
    }()
    
    private lazy var removeEmojiButton: ButtonComponent = {
        let button = ButtonComponent(token: viewModel.token, canOnlyDispatchAction: true)
        button.title = "Remove"
        button.action = { sender in
            let section = Int(arc4random()%3)
            if let randomIndexToDelte = self.viewModel.randomIndexToDelete(at: section) {
                sender.dispatch(action: RemoveEmojiAction(section: section, index: randomIndexToDelte))
            }
        }
        return button
    }()
    
    private lazy var suffleEmojiButton: ButtonComponent = {
        let button = ButtonComponent(token: viewModel.token, canOnlyDispatchAction: true)
        button.title = "Shuffle"
        button.action = { sender in
            sender.dispatch(action: ShuffleEmojiAction())
        }
        return button
    }()
    
    private lazy var stackView: UIStackView = {
        let stackView = UIStackView(arrangedSubviews: [self.addEmojiButton, self.removeEmojiButton, self.suffleEmojiButton])
        stackView.distribution = .fillEqually
        stackView.axis = .horizontal
        return stackView
    }()
    
    private lazy var emojiCollectionView: UICollectionViewComponent = {
        let collectionView = UICollectionViewComponent(token: viewModel.token)
        return collectionView
    }()
    
    private lazy var adapter: UICollectionViewAdapter = {
        let adapter = UICollectionViewAdapter(collectionViewComponent: self.emojiCollectionView, useDiff: true)
        return adapter
    }()
    
    ...
    
}
```

버튼 3개와 UICollectionViewComponent를 사용합니다. UICollectionViewAdapter는 테이블뷰 또는 컬렉션뷰에 데이터를 주입하고 발생하는 이벤트를 위임하는 데이터소스와 델리게이트를 컨펌한 클래스입니다. UICollectionViewAdapter가 SectionModel을 주입받아 UICollectionView에 섹션헤더 및 셀을 표시합니다.

버튼컴포넌트를 정의한 코드를 보면 button.action을 통해 버튼이 눌렸을 때 실행할 코드를 주입하는 것을 볼 수 있습니다. 각 버튼이 눌리면 버튼에 맞는 액션을 스토어에 보냅니다.

각 컴포넌트를 화면에 배치합니다. 이 예제에서는 SnapKit을 사용했습니다. SnapKit이외의 AutoLayout 헬퍼를 사용해도 됩니다. 아니면 순수 AutoLayout를 사용해도 됩니다.

```swift
...
    override func viewDidLoad() {
        super.viewDidLoad()
        self.view.addSubview(stackView)
        self.view.addSubview(emojiCollectionView)
        
        stackView.snp.makeConstraints { (make) in
            make.top.equalTo(self.view.safeAreaLayoutGuide)
            make.left.right.equalToSuperview()
            make.height.equalTo(48)
        }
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
...
```

마지막으로 중요한 것은 UICollectionView가 셀을 사용하려면 셀을 UICollectionView에 등록하듯이 컴포넌트를 사용하려면 UICollectionViewComponent에 컴포넌트를 등록해줘야 합니다.

```swift
extension EmojiCollectionViewController {
    fileprivate func setupEmojiCollectionView() {
        emojiCollectionView.register(component: EmojiSectionHeaderComponent.self, viewType: .header)
        emojiCollectionView.register(component: EmojiBoxComponent.self)
        emojiCollectionView.adapter = adapter
    }
}
```

EmojiCollectionViewController 전체 코드는 아래와 같습니다.

```swift
import UIKit
import RxSwift
import RxCocoa
import SnapKit
import ReactComponentKit


class EmojiCollectionViewController: UIViewController {
    
    private let disposeBag = DisposeBag()
    private let viewModel = EmojiCollectionViewModel()
    
    private lazy var addEmojiButton: ButtonComponent = {
        let button = ButtonComponent(token: viewModel.token, canOnlyDispatchAction: true)
        button.title = "Add"
        button.action = { sender in
            if let emoji = EmojiHelper.emoji() {
                sender.dispatch(action: AddEmojiAction(section: Int(arc4random()%3), emoji: emoji))
            }
        }
        return button
    }()
    
    private lazy var removeEmojiButton: ButtonComponent = {
        let button = ButtonComponent(token: viewModel.token, canOnlyDispatchAction: true)
        button.title = "Remove"
        button.action = { sender in
            let section = Int(arc4random()%3)
            if let randomIndexToDelte = self.viewModel.randomIndexToDelete(at: section) {
                sender.dispatch(action: RemoveEmojiAction(section: section, index: randomIndexToDelte))
            }
        }
        return button
    }()
    
    private lazy var suffleEmojiButton: ButtonComponent = {
        let button = ButtonComponent(token: viewModel.token, canOnlyDispatchAction: true)
        button.title = "Shuffle"
        button.action = { sender in
            sender.dispatch(action: ShuffleEmojiAction())
        }
        return button
    }()
    
    private lazy var stackView: UIStackView = {
        let stackView = UIStackView(arrangedSubviews: [self.addEmojiButton, self.removeEmojiButton, self.suffleEmojiButton])
        stackView.distribution = .fillEqually
        stackView.axis = .horizontal
        return stackView
    }()
    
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
        self.view.addSubview(stackView)
        self.view.addSubview(emojiCollectionView)
        
        stackView.snp.makeConstraints { (make) in
            make.top.equalTo(self.view.safeAreaLayoutGuide)
            make.left.right.equalToSuperview()
            make.height.equalTo(48)
        }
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

    override func didReceiveMemoryWarning() {
        super.didReceiveMemoryWarning()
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