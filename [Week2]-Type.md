## 👨‍💻Type
>실험 목표 : 비슷한 요소(상수, 변수, 함수)들을 추상화해 타입을 정의해봅시다.<br>
>객체지향적 관점에서 인스턴스가 서로 상호작용할 수 있도록 해봅시다

### 👨‍🔬실험 1

<details>
<summary>타입을 정의해보기 코드</summary>
    
```swift 
struct Shop {
    var productsList: [String?] = ["볼펜", "텀블러", "다이어리", "에코백", "머그컵", "후드집업"]
}
    
struct Camper {
    var budget: Int = 2000
    
    mutating func buy(productNumber: Int, manager: ShopManager)  {
        if manager.checkValid(productNumber: productNumber) {
            checkBuget(productNumber: productNumber, manager: manager)
        }
    }
    
    mutating func checkBuget(productNumber: Int, manager: ShopManager) {
        guard let product = manager.shop.productsList[productNumber] else {
            print("없는 상품입니다.")
            return
        }
        
        if budget == 0 {
            print("금액이 부족합니다.")
        } else {
            budget -= 1000
            print("\(product)구매완료")
            print("잔액이 \(budget) 남았습니다.")
            manager.sell(productNumber: productNumber)
        }
    }
}
    
    
```
    
</details>


### 🧑‍🔬실험 2

<details>
<summary>인스턴가 서로 객체지향적 소통할 수 있게 해보기 코드</summary>
    
```swift 
struct Shop {
    private var productsList: [String?] = ["볼펜", "텀블러", "다이어리", "에코백", "머그컵", "후드집업"]
    var name : String
    var isEmpty: Bool = true
    var nilCount: Int = 0
    
    init(name: String) {
        self.name = name
    }
    
    mutating func buy(camper: inout Camper) {
        while isEmpty {
            for (index,product) in productsList.enumerated() {
                if let unwrappingProduct = product {
                    print("\(index)번 상품은 \(unwrappingProduct)입니다.")
                }
            }
            for product in productsList {
                if product == nil {
                    self.nilCount += 1
                }
            }
                
            if nilCount == productsList.count {
                self.isEmpty = false
                print("구매 가능한 상품이 없습니다\n")
            } else {
                self.nilCount = 0
            }
            
            print("\n원하시는 상품의 번호를 선택해주세요 (-1 은 종료) : ", terminator: "")
            guard let productNumberString = readLine() else {
                print("입력이 잘못되었습니다.\n")
                continue
            }
            guard let productNumber = Int(productNumberString) else {
                print("입력이 잘못되었습니다.\n")
                continue
            }
            
            if productNumber == -1 {
                print("해당 샵의 물품 구매가 종료됩니다.")
                break
            }
            
            if productsList[productNumber] == nil {
                print("해당 상품은 품절입니다\n")
            } else {
                if camper.budget < 1000{
                    print("잔액이 부족합니다\n")
                    return
                }
                
                camper.budget -= 1000
                self.productsList[productNumber] = nil
                print("""
            ---------------------
            \(productNumber)번 상품이 구매되었습니다.
            남은 잔액은 \(camper.budget)원 입니다.
            ---------------------
            """)
            }
        }
    }
}
```

</details>


    
## 📖참고문서
[🍎 swift 공식문서 Structures and Classes](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/classesandstructures)<br>
[🍏 swift 공식문서 Choosing Between Structures and Classes](https://developer.apple.com/documentation/swift/choosing-between-structures-and-classes)<br>
[🍎 swift 공식문서 enumerated](https://developer.apple.com/documentation/swift/array/enumerated())<br>
[🍏 swift 공식문서 Private](https://developer.apple.com/documentation/os/oslogprivacy/3578096-private)<br>
[🍎 swift 공식문서 AccessControl](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/accesscontrol)<br>