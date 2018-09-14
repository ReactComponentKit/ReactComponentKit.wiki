RootViewModelType인 EmojiCollectionViewModel을 생성하고 store를 통해서 상태를 정의합니다.

```swift
class EmojiCollectionViewModel: RootViewModelType {
    
    private var emojiGroupList: [[String]]? = nil
    let rx_sections =  BehaviorRelay<[DefaultSectionModel]>(value: [])
    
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
}
```

EmojiCollection은 섹션 3개를 갖습니다. `emoji`상태가 문자열 배열을 3개 담고 있습니다. 각 배열이 하나의 섹션으로 변경됩니다. `emoji`상태를 처리하기 위해서 `emojiReducer`를 등록했습니다. 초기값은 모두 빈 배열입니다.

`logToConsole`은 리듀서에 진입하기 전에 상태를 콘솔에 출력하는 미들웨어입니다. `makeEmojiSectionModel`은 `emoji`상태를 UITableView나 UICollectionView가 소비할 수 있도록 섹션모델로 만들어주는 포스트웨어입니다.