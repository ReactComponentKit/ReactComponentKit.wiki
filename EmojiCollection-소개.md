<div align="center">
<img src="https://raw.githubusercontent.com/ReactComponentKit/EmojiCollection/master/art/shot.png" />
</div>

EmojiCollection은 SectionModel(이하 섹션모델)과 Diff알고리즘을 소개하기 위한 예제입니다. ReactComponentKit은 UITableView 그리고 UICollectionView를 섹션의 컨테이너로 정의합니다. 그리고 하나의 섹션은 여러 아이템모델을 가지고 있다고 정의합니다. 또한 섹션은 Diff알고리즘을 통해 아이템을 추가, 삭제 그리고 업데이트할 수 있습니다. ReactComponentKit은 Diff알고리즘을 위해 [DeepDiff](https://github.com/onmyway133/DeepDiff)라이브러리를 사용합니다.

섹션모델을 사용하면 UITableView와 UICollectionView를 아주 쉽게 사용할 수 있습니다. 마치 View가 ViewModel을 갖는 것처럼 Cell이 ItemModel을 갖고 하나의 Section은 [ItemModel] 집합과 HeaderModel 그리고 FooterModel을 가지고 있습니다.

섹션은 하나 이상의 ItemModel을 필수로 가지고 있어야 화면에 노출되며 HeaderModel과 FooterModel은 선택적으로 가질 수 있습니다. IteModel, HeaderModel 그리고 FooterModel은 UIViewComponent를 Cell의 ContentView로 사용하기 때문에 이전에 정의한 UIViewComponent를 쉽게 UITableView와 UICollectionView에 적용할 수 있습니다.

EmojiCollection을 만들어 보면서 실질적인 코드로 알아보겠습니다. 