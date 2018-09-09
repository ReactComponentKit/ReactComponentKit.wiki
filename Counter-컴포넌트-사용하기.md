앞서 정의한 컴포넌트는 UIView와 동일합니다. UIView를 사용하듯이 화면에 배치하면 됩니다. CounterViewController를 만들고 앞서 만든 컴포넌트를 배치합니다.

```swift
import UIKit
import ReactComponentKit

class CounterViewController: UIViewController {
    
    private lazy var viewModel: CounterViewModel = {
        return CounterViewModel()
    }()
    
    private lazy var countLabel: CountLabelComponent = {
        return CountLabelComponent(token: viewModel.token)
    }()
    
    private lazy var incrementButton: IncrementButtonComponent = {
        return IncrementButtonComponent(token: viewModel.token, canOnlyDispatchAction: true)
    }()
    
    private lazy var decrementButton: DecrementButtonComponent = {
        return DecrementButtonComponent(token: viewModel.token, canOnlyDispatchAction: true)
    }()

    override func viewDidLoad() {
        super.viewDidLoad()
        
        view.addSubview(countLabel)
        view.addSubview(incrementButton)
        view.addSubview(decrementButton)
        
        countLabel.snp.makeConstraints { (make) in
            make.center.equalToSuperview()
            make.left.right.equalToSuperview()
        }
        
        decrementButton.snp.makeConstraints { (make) in
            make.left.equalToSuperview()
            make.bottom.equalTo(view.safeAreaLayoutGuide)
            make.width.equalToSuperview().dividedBy(2)
            make.height.equalTo(48)
        }
        
        incrementButton.snp.makeConstraints { (make) in
            make.right.equalToSuperview()
            make.bottom.equalTo(view.safeAreaLayoutGuide)
            make.width.equalToSuperview().dividedBy(2)
            make.height.equalTo(48)
        }
    }
}
```

Redux 파이프라인을 통해 만들어진 새로운 상태는 Broadcast 방식으로 컴포넌트에 전달할 것이기에 CounterViewController에서 해줄일은 각 컴포넌트를 화면에 배치하는 것 이외에는 없습니다.