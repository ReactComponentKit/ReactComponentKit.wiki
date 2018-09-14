[EmojiCollection](https://github.com/ReactComponentKit/EmojiCollection)에 필요한 액션은 Emoji를 임의 섹션에 추가하거나 삭제하고 섹션의 이모지를 임의로 섞는 것입ㄴ다. 이를 위해서 3개의 액션을 정의합니다.

## AddEmojiAction

```swift
import Foundation
import BKRedux

struct AddEmojiAction: Action {
    let section: Int
    let emoji: String
}
```

Emoji유니코드를 담고 있는 emoji와 어느 섹션에 담을지를 담고 있는 section이 있습니다.

## RemoveEmojiAction

```swift
import Foundation
import BKRedux

struct RemoveEmojiAction: Action {
    let section: Int
    let index: Int
}
```

어느 섹션에서 지울지를 담고 있는 section과 어떤 Emoji를 지울지 담고 있는 index가 있습니다.

## ShuffleEmojiAction

```swift
import Foundation
import BKRedux

struct ShuffleEmojiAction: Action {
    
}
```
ShuffleEmojiAction는 3 개 섹션에 속한 Emoji를 랜덤으로 섞는 액션입니다. 따로 필요한 Payload가 없습니다.