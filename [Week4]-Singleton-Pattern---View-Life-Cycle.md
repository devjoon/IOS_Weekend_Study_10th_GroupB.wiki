## 👨‍💻 Singleton Pattern / View Life Cycle
>View Life Cycle과 관련된 메서드가 언제, 어떤 상황에서 호출되는지 알 수 있다.

>Singleton Pattern을 활용해 다수의 View Controller가 정보를 공유하도록 할 수 있다.


### 👨‍🔬 실험 1

<details>
<summary> ViewController 전환 시 호출되는 Life Cycle 관련 메서드를 확인해봅시다.</summary>
    

![](https://docs-assets.developer.apple.com/published/998efc4248/renderedDark2x-1683733156.png)

    
</details>


### 🧑‍🔬 실험 2 

<details>
<summary> Singleton Pattern을 활용해 다수의 ViewController에서 하나의 정보를 공유해봅시다. </summary>
    
```swift 
class PointManager {
    static let shared = PointManager(point: 50)
    private(set) var point: Int
    
    private init(point: Int) {
        self.point = point
    }
    
    func reducePoint() {
        self.point -= 50
    }
    
    func reset() {
        self.point = 50
    }
}
```
    
</details>


### 🧑‍🔬 추가 실험

<details>
<summary> 화면 전환 방식 (Push, Present) , super 키워드 </summary>
    
```swift 
    // push방식
@IBAction func goShopButton(_ sender: Any) {
        guard let vc = self.storyboard?.instantiateViewController(withIdentifier: "shop") else {
            return
        }
        
        self.navigationController?.pushViewController(vc, animated: true)
    }
```

</details>

    
## 📖참고문서
[🍎 swift 공식문서 Delegation](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/protocols/)<br>
[🍏 swift 공식문서 Protocol](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/protocols/)<br>
[🍎 super.viewDidLoad를 호출하는 이유는?](https://velog.io/@3dots3craters/super.viewDidLoad를-호출하는-이유는)

