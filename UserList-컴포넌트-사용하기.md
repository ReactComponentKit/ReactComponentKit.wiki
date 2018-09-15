UserListViewController를 만들고 컴포넌트를 배치해 보겠습니다. 화면에는 UITableViewComponent만 존재합니다. 

```swift
import UIKit
import RxSwift
import RxCocoa
import SnapKit
import ReactComponentKit

class UserListViewController: UIViewController {
    
    private let disposeBag = DisposeBag()
    private let viewModel = UserListViewModel()
    
    private let refreshControl = UIRefreshControl()
    
    private lazy var adapter: UITableViewAdapter = {
        let adapter = UITableViewAdapter(tableViewComponent: self.tableViewComponent, useDiff: true)
        return adapter
    }()
    
    private lazy var tableViewComponent: UITableViewComponent = {
        let component = UITableViewComponent(token: self.viewModel.token, canOnlyDispatchAction: true)
        return component
    }()
    
    private lazy var loadingComponent: LoadingComponent = {
        let component = LoadingComponent(token: self.viewModel.token, canOnlyDispatchAction: true)
        return component
    }()
    
    private lazy var errorComponent: ErrorComponent = {
        let component = ErrorComponent(token: self.viewModel.token, canOnlyDispatchAction: true)
        return component
    }()

    override func viewDidLoad() {
        super.viewDidLoad()
        self.view.addSubview(tableViewComponent)
        tableViewComponent.snp.makeConstraints { (make) in
            make.edges.equalToSuperview()
        }
        setupTableViewComponent()
        
        viewModel.rx_sections.asDriver()
            .drive(onNext: { [weak self] (sections) in
                guard let strongSelf = self else { return }
                strongSelf.adapter.set(sections: sections)
                strongSelf.refreshControl.endRefreshing()
            })
            .disposed(by: disposeBag)
        
        viewModel
            .rx_viewState
            .asDriver()
            .drive(onNext: applyViewState)
            .disposed(by: disposeBag)
        
        viewModel
            .rx_action
            .accept(LoadUsersAction())
        
        refreshControl
            .rx
            .controlEvent(.valueChanged)
            .map {
                AddNewUserAction(user: self.viewModel.newUser())
            }
            .bind(to: viewModel.rx_action)
            .disposed(by: disposeBag)
    }
    
    func applyViewState(viewState: ViewState) {
        
        UIApplication.shared.isNetworkActivityIndicatorVisible = false
        errorComponent.removeFromSuperViewController()
        loadingComponent.removeFromSuperViewController()
        
        switch viewState {
        case .loading:
            self.add(viewController: loadingComponent)
        case .list:
            break
        case .requesting:
            UIApplication.shared.isNetworkActivityIndicatorVisible = true
        case .error:
            self.add(viewController: errorComponent)
        }
    }
}

extension UserListViewController {
    fileprivate func setupTableViewComponent() {
        tableViewComponent.register(component: UserCardComponent.self)
        tableViewComponent.adapter = adapter
        tableViewComponent.tableView.refreshControl = refreshControl
    }
}
```

그러나 위 코드를 보면 loadingComponent 와 errorComponent를 가지고 있습니다. 이 컴포넌트는 `applyViewState(viewState:)`에서 사용됩니다. 각 뷰 상태에 따라 UIViewControllerComponent인 loadingComponent 와 errorComponent를 추가하거나 삭제합니다. 

UIRefreshControl는 새로운 사용자를 추가할 때 사용합니다. UITableView를 Pull-To-Down으로 내리면 아래 코드가 실행되어 AddNewUserAction이 스토어로 전달됩니다.

```swift
refreshControl
    .rx
    .controlEvent(.valueChanged)
    .map {
        AddNewUserAction(user: self.viewModel.newUser())
    }
    .bind(to: viewModel.rx_action)
    .disposed(by: disposeBag)
```