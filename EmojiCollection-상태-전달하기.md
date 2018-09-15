이제 EmojiCollection을 만들기 위해 필요한 모든 작업을 끝냈습니다. 다면 최종 상태를 컴포넌트에 전달해야만 화면에 컴포넌트가 그려지고 액션을 전달할 수 있을 것입니다. 이를 위해서 RootViewModeType인 `EmojiCollectionViewModel`을 다시 살펴봅시다.

[State 전달](https://github.com/ReactComponentKit/ReactComponentKit/wiki/State-%EC%A0%84%EB%8B%AC)문서에서 상태 전달 방법에는 Broadcast 방식과 직접 전달 방식이 있다고 하였습니다. EmojiCollection에서는 직접 상태를 전달하겠습니다. sections상태를 UICollectionViewComponent에 전달하고 UICollectionViewComponent가 각 셀에서 사용되는 컴포넌트에 직접 상태를 전달하는 방식입니다.

우선 새로운 상태가 전달되었을 때 실행되는 메서드인 `on(newState:)`메서드를 재정의합니다.

```swift
...
    override func on(newState: [String : State]?) {
        emojiGroupList = newState?["emoji"] as? [[String]]
        guard let sections = newState?["sections"] as? [SectionModel] else { return }
        rx_sections.accept(sections)
    }
...
```

코드는 아주 간단합니다. `rx_sections` 를 통해서 `sections`상태를 전달할 뿐입니다. `rx_sections`는 아래와 같이 정의되었습니다.

```swift
...
    let rx_sections =  BehaviorRelay<[SectionModel]>(value: [])
...
```

이제 `rx_sections`를 소비하는 EmojiCollectionViewController코드를 살펴봅시다.

```swift
class EmojiCollectionViewController: UIViewController {
...
    override func viewDidLoad() {
        super.viewDidLoad()
        ...
        
        viewModel.rx_sections.asDriver()
            .drive(onNext: { [weak self] (sections) in
                guard let strongSelf = self else { return }
                strongSelf.adapter.set(sections: sections)
            })
            .disposed(by: disposeBag)
    }
...
}
```

sections라는 섹션모델이 전달되면 UICollectionViewAdapter에 설정해 주는 것이 전부입니다. 이렇게 하면 화면에 Emoji섹션이 화면에 노출됩니다. Add, Remove 버튼을 마구 눌러 보면 임의 emoji가 임의 섹션에 추가 및 삭제 되는 것을 볼 수 있습니다. Shuffle버튼을 누르면 섹션에 속한 Emoji들이 임의로 섞이게 됩니다.

<div align="center">
<img src="https://github.com/ReactComponentKit/EmojiCollection/raw/master/art/video.gif" />
</div>


참고로 EmojiCollectionViewModel의 전체 코드는 아래와 같습니다.

```swift
import RxSwift
import RxCocoa
import BKRedux
import ReactComponentKit

class EmojiCollectionViewModel: RootViewModelType {
    
    private var emojiGroupList: [[String]]? = nil
    let rx_sections =  BehaviorRelay<[SectionModel]>(value: [])
    
    override init() {
        super.init()
        
        store.set(
            state: [
                "emoji": [
                    [String](),
                    [String](),
                    [String]()
                ]
            ],
            reducers: [
                "emoji": emojiReducer
            ],
            middlewares: [
                logToConsole
            ],
            postwares: [
                makeEmojiSectionModel
            ])
    }
    
    override func on(newState: [String : State]?) {
        emojiGroupList = newState?["emoji"] as? [[String]]
        guard let sections = newState?["sections"] as? [SectionModel] else { return }
        rx_sections.accept(sections)
    }
    
    func randomIndexToDelete(at section: Int) -> Int? {
        guard let emojiGroupList = emojiGroupList else { return nil }
        guard emojiGroupList[section].count > 0 else { return nil }
        return Int(arc4random()) % emojiGroupList[section].count
    }
}
```