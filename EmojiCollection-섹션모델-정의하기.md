SectionModel은 UITableView 또는 UICollectionView 와 UIViewComponent를 연결시켜 주는 모델입니다. 앞서 정의한 EmojiSectionHeaderComponent와 EmojiBoxComponent를 UICollectionView에서 사용하기 위해서 아래와 같이 섹션 및 아이템 모델을 정의합니다.

## EmojiSectionHeaderModel

```swift
import ReactComponentKit

struct EmojiSectionHeaderModel: ItemModel {
    var id: Int {
        return title.hashValue
    }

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

EmojiSectionHeaderComponent를 UICollectionView에서 사용하기 위해서 EmojiSectionHeaderModel을 정의했습니다. 컴포넌트에 주입할 데이터(이 예제에서는 title)와 컴포넌트가 UICollectionView에서 차지할 크기 그리고 사용할 컴포넌트를 정의했습니다. 위와 동일하게 아이템 모델도 정의합니다.

## EmojiBoxModel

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

EmojiBoxComponent를 UICollectionView에서 사용하기 위해서 EmojiBoxModel을 정의했습니다. 컴포넌트에 주입할 데이터(이 예제에서는 emoji)와 컴포넌트가 UICollectionView에서 차지할 크기 그리고 사용할 컴포넌트를 정의했습니다. 