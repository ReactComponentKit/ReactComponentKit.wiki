EmojiCollection을 ReactComponentKit으로 구현하기 전에 Emoji 유니코드 문자를 랜덤으로 생성하고 배열을 랜덤으로 섞을 수 있는 유틸리티 확장 메서드를 먼저 정의합니다.

EmojiHelper는 Emoji유니코드 범위에서 랜덤으로 Emoji유니코드를 생성합니다.

```swift
import Foundation

enum EmojiHelper {
    private static let emojis = (0x1F600...0x1F64F)
    static func emoji() -> String? {
        return UnicodeScalar(emojis.random).map(String.init)
    }
}
```

`참고` Emoji유니코드는 [Full Emoji List](https://unicode.org/emoji/charts/full-emoji-list.html)에서 확인할 수 있습니다.

위 코드에서 random은 Range에서 랜덤으로 수를 생성하는 Range확장 함수입니다.

```swift
import Foundation


/// @see { https://stackoverflow.com/questions/34712453/how-to-generate-a-random-number-in-a-range-10-20-using-swift }
extension CountableRange where Bound == Int {
    var random: Int {
        return lowerBound + numericCast(arc4random_uniform(numericCast(count)))
    }
    
    func random(_ n: Int) -> [Int] {
        return (0..<n).map { _ in random }
    }
}

extension CountableClosedRange where Bound == Int {
    var random: Int {
        return lowerBound + numericCast(arc4random_uniform(numericCast(count)))
    }
    
    func random(_ n: Int) -> [Int] {
        return (0..<n).map { _ in random }
    }
}
```

나중에 Emoji목록을 랜덤으로 섞는 기능을 구현하는데 이 때 shuffle() Array 확장을 사용합니다.

```swift
import Foundation

extension Array {
    mutating func shuffle() {
        for _ in 0..<count {
            sort { (_,_) in arc4random() < arc4random() }
        }
    }
}
```