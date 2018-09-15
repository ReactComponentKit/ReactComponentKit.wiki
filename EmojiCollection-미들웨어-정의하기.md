[EmojiCollection](https://github.com/ReactComponentKit/EmojiCollection) 예제에서는 현재 상태를 콘솔에 출력하는 미들웨어를 사용하려고 합니다. 미들웨어로 정의한 함수는 포스트웨어와 동일한 함수 시그니처를 가지고 있기 때문에 포스트웨어로도 사용할 수 있습니다.

```swift
import BKRedux

func logToConsole(state: [String:State], action: Action) -> [String:State] {
    print("[## LOGGING ##] action: \(String(describing: action)) :: state: \(state)")
    return state
}
```

간단하게 액션과 현재 상태를 출력하고 있습니다.