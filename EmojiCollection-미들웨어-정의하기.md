[EmojiCollection](https://github.com/ReactComponentKit/EmojiCollection) 예제에서는 현재 상태를 콘솔에 출력하는 미들웨어를 사용하려고 합니다. 미들웨어로 정의한 함수는 포스트웨어와 동일한 함수 시그니처를 가지고 있기 때문에 포스트웨어로도 사용할 수 있습니다.

```swift
import BKRedux
import RxSwift

func logToConsole(state: State, action: Action) -> Observable<State> {
    print("[## LOGGING ##] action: \(String(describing: action)) :: state: \(state)")
    return .just(state)
}
```

간단하게 액션과 현재 상태를 출력하고 있습니다.