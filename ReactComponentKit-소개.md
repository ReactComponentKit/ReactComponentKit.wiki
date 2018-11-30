ReactComponentKit은 컴포넌트를 기반으로 UIViewController를 쉽게 작성하고 관리할 수 있게 도와주는 iOS 라이브러리입니다. 컴포넌트를 바탕으로 화면을 구성하는 [React](https://reactjs.org/) 라이브러리에서 아이디어를 얻었습니다. React 라이브러리가 한 쌍의 `<div></div>`를 컴포넌트로 정의하듯이 ReactComponentKit은 UIView를 하나의 컴포넌트로 정의합니다. 여러 컴포넌트를 만들고 재사용하여 다양한 화면을 쉽게 만들고 관리할 수 있습니다.

또한 React 세계에서 상태를 한 곳에서 관리하고 단방향 데이터 흐름을 위해서 Redux를 사용하듯이 ReactComponentKit도 Redux를 사용하여 UIViewController의 상태와 단방향 데이터 흐름을 지원합니다. 함수 단위로 Middleware, Reducer 그리고 Postware를 사용하여 Redux의 데이터 파이프라인을 구성할 수 있습니다. Redux를 사용하여 복잡한 기능을 함수 단위로 잘게 나눌 수 있습니다. 그리고 작성한 함수는 재사용 가능하여 또 다른 UIViewController를 위한 Redux 데이터 파이프라인을 만들 때 사용할 수 있습니다. 함수 단위로 기능을 잘게 나누면 코드를 최대한 짧게 작성할 수 있어서 유지보수도 쉽게 할 수 있습니다.

ReactComponentKit은 React와 달리 MVVM을 같이 사용합니다. React는 아래처럼 `<RootComponent />` 가 모든 하위 컴포넌트를 포함하고 있는 구조입니다. RootComponent에서 변경된 상태나 props가 하위 컴포넌트로 전달되고 전달되는 방식입니다. `<Redux />`를 적용하더라도 global한 Redux 스토어를 사용하여 RootComponent 를 감싸고 있습니다.

```
<Redux>
	<RootComponent>
		<ChildComponent>
			...
		</ChildComponent>
	</RootComponent>
</Redux>
```

iOS에서도 같은 방식으로 구현할 수 있습니다. global한 스토어를 하나만 두고 iOS 앱의 모든 화면의 상태를 한 곳에서 관리할 수 있습니다. 그러나 ReactComponentKit은 그렇게 하지 않았습니다. 

ReactComponentKit은 global한 Redux 스토어가 없습니다. 그 이유는 iOS앱은 네비게이션 구조상 같은 화면이 여러번 네비게이션 스택에 존재할 수 있기 때문입니다. 이럴 경우 스토어가 너무 Massive하게 커질 수 있고 같은 화면이지만 상태를 서로 달리 관리하는게 더 복잡해질 수도 있기 때문입니다. 

ReactComponentKit은 UIViewController 가 각각 ViewModel을 갖고 ViewModel은 자신만의 Redux Store를 갖습니다.

컴포넌트가 보낸 액션은 모두 UIViewController의 ViewModel을 거쳐 Store에 전달됩니다. Store는 전달 받은 액션에 따라 새로운 상태를 만들어 내고 다시 ViewModel로 전달합니다. ViewModel은 전달 받은 새로운 상태를 다시 컴포넌트에 전달해 컴포넌트가 새로운 상태에 적절히 반응할 수 있도록 합니다.

아래는 이 과정을 그려본 그림입니다. ReactComponentKit의 아키텍처와 데이터 흐름을 나타내었습니다.

<div align="center">
<img src="https://raw.githubusercontent.com/ReactComponentKit/ReactComponentKit/master/art/ReactComponentKit.png" />
</div>

**(1) :** 컴포넌트는 dispatch(action:) 메서드를 사용하여 ViewModel에 사용자가 정의한 액션을 전달합니다.

**(2) :** ViewModel은 전달 받은 액션을 Store에 전달합니다. beforeDispatch(action:) 메서드를 ViewModel에서 오버라이드하여 사용하면 액션을 Store에 보내기 전에 특정 작업을 수행할 수 있습니다. 예를 들면, 비동기 액션을 실행할 때 화면을 Loading화면으로 변경하는 것등을 할 수 있습니다. 실제로 적용한 코드는 [UserList](https://github.com/ReactComponentKit/UserList) 예제에서 찾을 수 있습니다.

**(3) :** Store는 현재 상태를 Middleware로 보냅니다. Store의 Redux 데이터 파이프라인에 등록한 여러 Middleware는 등록한 순서대로 순차적으로 실행됩니다. Middleware에서 필요시 현재 상태를 변경하여 새로운 Mutable State를 Reducer로 전달합니다. 

Redux 데이터 파이프라인에 등록한 Reducer는 RxSwift의 ConcurrentQueue에서 Concurrent하게 실행됩니다. Reducer에서 API 요청을 하는 등의 작업을 할 수 있습니다.

Reducer를 거친 상태는 Postware로 전달됩니다. Postware는 ReactComponentKit에만 있는 개념으로 리듀서 그룹을 거쳐 생성된 상태에서 특정 값을 디스크에 캐쉬하거나 특정 raw데이터를 컬렉션뷰나 테이블뷰를 위한 섹션모델로 변경하기 위해 사용할 수 있습니다.

Store의 Redux 데이터 파이프라인은 모두 Background thread에서 실행됩니다. 

**(4) :** Redux 데이터 파이프라인을 거친 새로운 상태인 New State는 Store로 전달됩니다.

**(5) :** Store는 곧 바로 New State를 ViewModel로 전달됩니다. 이 곳에서 컴포넌트에 상태를 다시 전달할 수 있습니다. 컴포넌트에 상태를 다시 전달하는 작업은 자동으로 이뤄지지 않습니다. 반드시 프로그래머가 직접 처리해줘야 합니다. 그 이유는 단순한 UIView 컴포넌트와 컬렉션뷰나 테이블뷰에 포함된 컴포넌트에 상태를 전달하는 방법을 서로 달리 해야 하기 때문입니다. 더 자세한 얘기는 별도 장에서 다루겠습니다.

**(6) :** 프로그래머가 정한 방식으로 컴포넌트에 새로운 상태가 전달됩니다. 새로운 상태를 전달받은 컴포넌트는 UIView 다시 그리는 것과 같이 적절하게 반응합니다.
