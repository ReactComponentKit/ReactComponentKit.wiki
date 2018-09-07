<div align="center">
<img src="https://raw.githubusercontent.com/ReactComponentKit/ReactComponentKit/master/art/ReduxPipeline.png" />
</div>

Redux 파이프라인은 현재 상태와 액션이 입력되면 새로운 상태가 출력되는 순수 함수로 생각할 수 있습니다.

```swift
func redux(state: State, action: Action) -> State {
    ...
}
```

ReactComponentKit은 현재 상태와 액션을 바탕으로 새로운 상태를 만들기 위해서 Middleware, Reducer, Postware 를 사용합니다.


 * 상태(State)
 	* 상태는 [String:Any] 타입 딕셔너리입니다.
 * 미들웨어(Middleware)
	 * Redux 파이프라인에는 여러개의 미들웨어를 등록할 수 있습니다.
	 * 등록한 미들웨어는 등록된 순서대로 순차적으로 실행됩니다.
	 * 콘솔로 로그를 출력하거나 서버에 로그를 보내는 작업 등을 할 수 있습니다.
	 * 때로는 리듀서 전에 디스크에서 캐쉬 값을 읽어와 상태에 추가할 수도 있습니다.
	 * 현재 상태로 리듀서 전에 필요한 작업을 하는 곳으로 생각할 수 있습니다.
 * 리듀셔(Reducer)
	 * Redux 파이프라인에는 여러개의 리듀서를 등록할 수 있습니다.
 	 * 리듀서는 상태의 각 항목을 처리합니다.
 	 * 여러개의 리듀서는 Concurrent Queue에서 각각 실행됩니다.
 	 * 각각 실행하여 만든 상태 조각을 모아 하나의 새로운 상태를 만듭니다.
 * 포스트웨어(Postware)
 	* Redux 파이프라인에는 여러개의 포스트웨어를 등록할 수 있습니다.
 	* 등록한 포스트웨어는 등록된 순서대로 순차적으로 실행됩니다.
 	* 캐쉬에 값을 저장하거나 섹션 모델을 만드는 작업 등을 할 수 있습니다.
 	* 만들어진 최종 신규 상태로 각 컴포넌트에 전달되기 전에 필요한 작업을 하는 곳으로 생각할 수 있습니다.

의사코드로 정리하면 아래와 같습니다.

```swift
func redux(state: State, action: Action) -> State {
    var mutableState1 = do(with: (state, action), sequentially: [midleware1, midleware2, ...])
    var mutableState2 = do(with: (mutableState1, action), concurrently: [reducer1, reducer2, ...])
    var newState = do(with: (mutableState2, action), sequentially: [postware1, postware2, ...])
    return newState 
}
```



