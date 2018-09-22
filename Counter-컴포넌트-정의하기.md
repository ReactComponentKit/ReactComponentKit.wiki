<div align="center">
<img src="https://raw.githubusercontent.com/ReactComponentKit/Counter/master/art/counter.png" />
</div>

위 그림을 보면 화면에 필요한 요소는 카운트를 표시할 UILabel과 +, - 액션을 처리할 UIButton이 필요합니다. 이들 각각을 UIViewComponent를 사용해 컴포넌트로 만들어 봅시다. 단, 범용적으로 쓰일 수 있는 컴포넌트가 아니라 코드 단순화를 위해서 이 예제만을 위한 컴포넌트로 만들어 보겠습니다.

#### CountLabelComponent

```swift
import Foundation
import BKRedux
import ReactComponentKit
import SnapKit

class CountLabelComponent: UIViewComponent {
    
    private lazy var label: UILabel = {
        let label = UILabel(frame: .zero)
        label.font = UIFont.boldSystemFont(ofSize: 40)
        label.textColor = UIColor.black
        label.text = "0"
        label.textAlignment = .center
        return label
    }()
    
    override var contentSize: CGSize {
        return label.intrinsicContentSize
    }
    
    override func setupView() {
        addSubview(label)
        label.snp.makeConstraints { (make) in
            make.edges.equalToSuperview()
        }
    }
    
    override func on(state: State) {
        guard let countState = state as? CounterState else { return }
        label.text = String(countState.count)
    }
}
```

CountLabelComponent는 화면에 카운트를 표시하는 UILabel을 담고 있는 컴포넌트입니다. `setupView()`에서 label을 배치하고 `on(state:)` 메서드를 통해서 새로운 상태를 전달받고 label 을 업데이트합니다.

#### IncrementButtonComponent

```swift
import ReactComponentKit
import RxSwift
import RxCocoa

class IncrementButtonComponent: UIViewComponent {
    
    private let disposeBag = DisposeBag()
    private lazy var button: UIButton = {
        let button = UIButton(type: .system)
        button.frame = .zero
        button.setTitle("+", for: [])
        button.titleLabel?.font = UIFont.boldSystemFont(ofSize: 30)

        button.rx.tap.map { IncrementAction(payload: 1) }.bind(onNext: dispatch).disposed(by: disposeBag)
        
        return button
    }()
    
    override func setupView() {
        addSubview(button)
        button.snp.makeConstraints { (make) in
            make.edges.equalToSuperview()
        }
    }
}
```

`+` 버튼입니다. `setupView()`에서 UIButton을 배치하고 버튼을 탭하면 IncrementAction에 payload 1을 담아 dispatch 메서드로 액션을 보냅니다. 상태가 없는 컴포넌트입니다.

#### DecrementButtonComponent

```swift
import ReactComponentKit
import RxSwift
import RxCocoa

class DecrementButtonComponent: UIViewComponent {
    
    private let disposeBag = DisposeBag()
    private lazy var button: UIButton = {
        let button = UIButton(type: .system)
        button.frame = .zero
        button.setTitle("-", for: [])
        button.titleLabel?.font = UIFont.boldSystemFont(ofSize: 30)
        
        button.rx.tap.map { DecrementAction(payload: 1) }.bind(onNext: dispatch).disposed(by: disposeBag)
        
        return button
    }()
    
    override func setupView() {
        addSubview(button)
        button.snp.makeConstraints { (make) in
            make.edges.equalToSuperview()
        }
    }
}
```
`-` 버튼입니다. `setupView()`에서 UIButton을 배치하고 버튼을 탭하면 DecrementAction에 payload 1을 담아 dispatch 메서드로 액션을 보냅니다. 상태가 없는 컴포넌트입니다.
