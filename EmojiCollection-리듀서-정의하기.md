EmojiReducer는 3개 액션을 처리하여 emoji 상태를 업데이트합니다.

 * AddEmojiAction
 	* 임의 Emoji를 임의 섹션에 추가합니다. 
 * RemoveEmojiAction
 	* 임의 섹션에서 임의 Emoji를 삭제합니다. 
 * ShuffleEmojiAction
 	* 3개 섹션의 모든 Emoji를 임의로 섞습니다.

```swift
import Foundation
import BKRedux
import RxSwift

func emojiReducer(name: String, state: State?) -> (Action) -> Observable<ReducerResult> {
    return { (action) in
        guard let prevState = state as? [[String]] else { return Observable.just(ReducerResult(name: name, result: [])) }
        
        var newState = prevState
        
        switch action {
        case let addEmoji as AddEmojiAction:
            newState[addEmoji.section].append(addEmoji.emoji)
        case let removeEmoji as RemoveEmojiAction:
            newState[removeEmoji.section].remove(at: removeEmoji.index)
        case is ShuffleEmojiAction:
            for (index, var section) in prevState.enumerated() {
                section.shuffle()
                newState[index] = section
            }
        default:
            break
        }
        
        return Observable.just(ReducerResult(name: name, result: newState))
    }
}
``` 

emojiReducer는 액션에 따라 emoji 상태를 업데이트하여 새로운 상태를 반환합니다.