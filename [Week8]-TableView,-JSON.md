## 👨‍💻 TableView
>TableView를 생성할 수 있다. <br>
TableView의 Section과 Row의 개념을 이해하고, 원하는 정보를 Cell 에 표현할 수 있다.


### 👨‍🔬 실험 : 원하는 정보를 Section에 맞게 tableView에 표시하기

<details>
<summary>ViewController</summary>

```swift
import UIKit

enum FoodType: String, CaseIterable {
    case American
    case Chinese
    case Korean
    case Japanese
}

struct Food {
    let name: String
    var price: Int
}

class ViewController: UIViewController {
    @IBOutlet weak var tableView: UITableView!
    
    let foodType = FoodType.allCases
    
    var menu: [FoodType: [Food]] = [
        .American: [
            Food(name: "햄버거", price: 5000),
            Food(name: "피자", price: 18000),
            Food(name: "아메리카노", price: 41000)
        ],
        .Chinese: [
            Food(name: "탕수육", price: 18000)
        ],
        .Korean: [
            Food(name: "비빔밥", price: 8000),
            Food(name: "돼지갈비", price: 20000)
        ],
        .Japanese: [
            Food(name: "스시", price: 20000),
            Food(name: "스윙스(돈까스)", price: 5000)
        ]
    ]

    
    override func viewDidLoad() {
        super.viewDidLoad()
    
        tableView.dataSource = self
    }
}

extension ViewController: UITableViewDataSource {
    func numberOfSections(in tableView: UITableView) -> Int {
        return self.menu.count
    }
    
    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        guard let cell = tableView.dequeueReusableCell(withIdentifier: "MenuTableViewCell", for: indexPath) as? MenuTableViewCell else { return UITableViewCell()}
        
        cell.menuLable.text = menu[foodType[indexPath.section]]?[indexPath.row].name
        cell.priceLabel.text = menu[foodType[indexPath.section]]?[indexPath.row].price.description
        
        return cell
    }
    
    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        switch section {
        case 0:
            return menu[.American]?.count ?? 0
        case 1:
            return menu[.Chinese]?.count ?? 0
        case 2:
            return menu[.Korean]?.count ?? 0
        case 3:
            return menu[.Japanese]?.count ?? 0
        default:
            return 0
        }
    }
    
    func tableView(_ tableView: UITableView, titleForHeaderInSection section: Int) -> String? {
        return foodType[section].rawValue
    }
}
```
</details>

<details>
<summary>MenuTableViewCell</summary>
    
```swift
import UIKit

class MenuTableViewCell: UITableViewCell {

    @IBOutlet weak var menuLable: UILabel!
    @IBOutlet weak var circleImage: UIImageView!
    @IBOutlet weak var priceLabel: UILabel!

}
```
</details>

## 👨‍💻 JSON
>JSON의 구조를 알고, 직접 만들어볼 수 있다. <br>
JSON 데이터를 우리가 정의한 타입의 인스턴스로 파싱할 수 있다. <br>
JSON 데이터파일에 대한 휴먼에러를 조심하자!!!
    
### 👨‍🔬 실험 : JSON 데이터를 파싱해봅시다.
<details>
<summary>CamperInfo</summary>
    
```swift
struct CamperInfo: Decodable {
    let name: String
    let season: Int
    let phoneInfo: String
}
```
</details>

<details>
<summary>ViewController</summary>

```swift
class ViewController: UIViewController {
    var camperInfo: [CamperInfo] = []
    
    override func viewDidLoad() {
        super.viewDidLoad()
        guard let dataAsset = NSDataAsset(name: "JSONTest") else { return }
        
        let jsonDecoder = JSONDecoder()
        
        do {
            camperInfo = try jsonDecoder.decode([CamperInfo].self, from: dataAsset.data)
        } catch {
            print(error.localizedDescription)
        }
        
        print(camperInfo)
    }
}
```
</details>