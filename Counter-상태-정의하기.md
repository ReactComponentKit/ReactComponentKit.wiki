State 프로토콜을 구현하여 CounterState를 정의합니다.
```swift
struct CounterState: State {
    var count: Int = 0
    var error: (Error, Action)? = nil
}
```

그리고 RootViewModelType인 CounterViewModel을 생성하고 CounterState와 연결합니다.

```swift
import Foundation
import ReactComponentKit
import BKRedux

struct CounterState: State {
    var count: Int = 0
    var error: (Error, Action)? = nil
}

class CounterViewModel: RootViewModelType<CounterState> {
    override init() {
        super.init()
        store.set(
            initailState: CounterState(),
            reducers: [
                StateKeyPath(\CounterState.count): countReducer
            ])
    }
    
    ...
}
```

`count`상태를 정의하고 `count`상태를 전담하는 countReducer를 등록했습니다. 참고로 `count`상태는 `Int` 정수 타입입니다. 초기값을 0으로 설정했습니다.