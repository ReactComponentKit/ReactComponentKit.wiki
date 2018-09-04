ReactComponentKit은 4종류의 컴포넌트를 제공합니다.

* [UIViewComponent](https://github.com/ReactComponentKit/ReactComponentKit/wiki/Component-%EC%A2%85%EB%A5%98#uiviewcomponent)
* [UITableViewComponent](https://github.com/ReactComponentKit/ReactComponentKit/wiki/Component-%EC%A2%85%EB%A5%98#uitableviewcomponent)
* [UICollectionViewComponent](https://github.com/ReactComponentKit/ReactComponentKit/wiki/Component-%EC%A2%85%EB%A5%98#uicollectionviewcomponent)
* [UIViewControllerComponent](https://github.com/ReactComponentKit/ReactComponentKit/wiki/Component-%EC%A2%85%EB%A5%98#uiviewcontrollercomponent)

## UIViewComponent
![](https://raw.githubusercontent.com/ReactComponentKit/ReactComponentKit/master/art/UIViewComponent.png)

`UIViewComponent` 는 `UIView`를 상속한 단순한 View입니다. 

UIViewComponent는 ReactComponentKit에서 최소 단위 컴포넌트입니다. UIViewComponent에서는 여러 자식 뷰를 레이아웃(배치)하고 관리합니다. 그리고 버튼, 뷰 클릭과 같이 특정 이벤트에 반응하여 적절한 Action을 Dispatch 합니다. 또한 Store의 Redux 파이프라인을 거친 새로운 상태도 받습니다. 

아래는 [Counter](https://github.com/ReactComponentKit/Counter/) 예제에서 작성한 [CountLabelComponent](https://github.com/ReactComponentKit/Counter/blob/master/CounterApp/CounterApp/Components/CountLabelComponent.swift) 구현 코드입니다.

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
    
    override func on(state: [String : State]?) {
        guard let count = state?["count"] as? Int else { return }
        label.text = String(count)
    }
}
```

UILabel인 자식뷰를 배치하고 `on(state:)` 메서드를 통해 새로운 상태를 전달 받는 것을 확인할 수 있습니다. 다양한 컴포넌트를 만드는 방법은 차후에 예제를 만드는 튜토리얼에서 다루겠습니다.

## UITableViewComponent

## UICollectionViewComponent

## UIViewControllerComponent
