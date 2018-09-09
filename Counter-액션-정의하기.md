[Counter](https://github.com/ReactComponentKit/Counter)에서 필요한 액션은 정수를 증가시키거나 감소시키는 것입니다. 이를 `IncrementAction`과 `DecrementAction`으로 정의합니다.

```swift
import Foundation
import BKRedux

struct IncrementAction: Action {
    let payload: Int
    
    init(payload: Int = 1) {
        self.payload = payload
    }
}
```

```swift
import Foundation
import BKRedux

struct DecrementAction: Action {
    let payload: Int
    
    init(payload: Int = 1) {
        self.payload = payload
    }
}
```

payload를 통해 증감할 값을 임의로 설정할 수 있습니다. 이번 예제에서는 1씩 증감하는 카운터로 가정합니다.

