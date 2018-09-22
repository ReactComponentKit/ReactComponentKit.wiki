EmojiCollection 예제는 UICollectionView를 사용하기 때문에 raw데이터를 섹션모델을 만들어주는 포스트웨어가 반드시 필요합니다. 아래와 같이 포스트웨어를 정의합니다.

```swift
import RxSwift
import BKRedux
import ReactComponentKit

func makeEmojiSectionModel(state: State, action: Action) -> Observable<State> {
    guard let emojiCollectionState = state as? EmojiCollectionState else { return .just(state) }
    
    let emojiGroupList = emojiCollectionState.emoji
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
    
    var newState = emojiCollectionState
    newState.sections = sections
    return .just(newState)
}
```

`emoji`상태로 가지고 있던 2차원 배열인 `[[String]]`을 각 Emoji섹션모델로 만들어줍니다. 위 코드에서 DefaultSectionModel은 SectionModel 프로토콜을 디폴트로 정의한 구현체입니다. 물론 SectionModel을 구현해 커스텀 SectionModel을 정의해 사용해도 됩니다.