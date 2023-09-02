## 👨‍💻Optional
>실험 목표 : Optional 직접 다뤄보고 다양한 방식으로 Unwrapping
>Optional Unwrapping과 조건문 등을 활용하여 옵셔널과 예외사항을 처리하는 함수를 작성

### 👨‍🔬실험 1

<details>
<summary>if let</summary>
    
```swift 
for (index, product) in productsList.enumerated() {
    if let result = product {
        print("\(index)번 상품은 \(result)입니다.")
    } else {
        print("없음")
    }
}
```
    
</details>

<details>
<summary>guard let</summary>
    
```swift 
    for index in 0..<productsList.count {
    guard let product = productsList[index] else {
        print("상품없음")
        break
    }
    print("\(index)번 상품은 \(product)입니다.")
}
```
    
</details>

<details>
<summary>switch</summary>
    
```swift 
for index in 0..<productsList.count {
    switch productsList[index] {
        case .none:
            print("상품없음")

        case .some(let product):
            print(product)
    }
}
```
    
</details>

<details>
<summary>Nil-Coalescing</summary>
    
```swift 
for index in 0..<productsList.count {
    print("\(index)번 상품은 \(productsList[index] ?? "상품없음")입니다.")
}
```
    
</details>

<details>
<summary>고차 함수 활용</summary>
    
```swift 
let unwrappedProductsList = productsList.compactMap{ $0 }
    
for (index, product) in unwrappedProductsList.enumerated() {
    print("\(index)번 상품은 \(product)입니다.")
}
```
    
</details>






### 🧑‍🔬실험 2

<details>
<summary>코드</summary>
    
```swift 
var budget: Int = 3000
var productsList: [String?] = ["볼펜", "텀블러", "다이어리", "에코백", "머그컵", "후드집업"]
var isEmpty: Bool = true
var nilCount: Int = 0

func explainProduct() {
    while isEmpty { // 조건을 budget 으로 변경하여 버짓이 1000 아래가 아닐때로 관리해보자
        for (index,product) in productsList.enumerated() {
            if let unWrappingProduct = product {
                print("\(index)번 상품은 \(unWrappingProduct)입니다.")
            }
        }
        
        for product in productsList {
            if product == nil {
                nilCount += 1
            }
        }
        // isEmpty 라는 컬랙션 타입이 있다, 조건상 프로덕트리스트의 원소를 제거가 불가능하기에 . 제거가 가능하다면 이즈엠티를 이용하자
        if nilCount == productsList.count {
            isEmpty = false
            print("구매 가능한 상품이 없습니다\n")
            continue
        }
        
        nilCount = 0
        
        print("\n원하시는 상품의 번호를 선택해주세요 (-1 은 종료) : ", terminator: "")
        if let productNumberString = readLine() { // 가드를 이용하도록 해보자 빠른종료를 위해서 , 에러처리 , 가독성 측면에서도 가드가 좋다, 외부에서도 사용하기 용이하다
            guard let productNumber = Int(productNumberString) else {
                print("입력이 잘못되었습니다.\n")
                continue
            }
            
            guard productNumber < productsList.count else {
                print("구매 가능한 상품 번호를 초과하였습니다.\n")
                continue
            }
            
            if productNumber == -1 {
                print("물품 구매가 종료됩니다.")
                break
            }else{
                buy(productNumber: Int(productNumber))
            }
        }
    }
}
    
func buy(productNumber: Int) {
    
    if productsList[productNumber] == nil {
        print("해당 상품은 품절입니다\n")
    }else{
        if budget < 1000{
            print("잔액이 부족합니다\n")
            return
        }// 품목 가격을 1000원으로 통일해서 가능하지만, 좋은 방식은 아니다
        
        budget -= 1000
        productsList[productNumber] = nil
        print("""
        \(productNumber)번 상품이 구매되었습니다.
        남은 잔액은 \(budget)원 입니다.\n
        """)
    }
}

explainProduct()

```
    
</details>

### 👩‍🔬추가 실험

<details>
<summary>throws - throw / do - try - catch</summary>
    
```swift
var budget: Int = 2000
var productsList: [String?] = ["볼펜", "텀블러", "다이어리", "에코백", "머그컵", "후드집업"]

enum BuyError: LocalizedError {
    case soldOut
    case notEnoughMoney(budget: Int)
    case nothingProduct
    
    var errorDescription: String? {
        switch self {
        case .soldOut:
            return "품절"
        case .notEnoughMoney(budget: budget):
            return "잔액이 없습니다. 잔액 \(budget)"
        case .nothingProduct:
            return "없는 품목"
        default:
            return "없는 품목"
        }
    }
}


func buy(productNumber: Int) throws {
    guard productNumber <= productsList.count else {
        throw BuyError.nothingProduct
    }

    guard let product = productsList[productNumber] else {
        throw BuyError.soldOut
    }

    guard budget != 0 else {
        throw BuyError.notEnoughMoney(budget: budget)
    }

    productsList[productNumber] = nil
    budget -= 1000
    print("\(product)구매완료")
}
                                            
do {
    try buy(productNumber: 1)
    try buy(productNumber: 2)
    try buy(productNumber: 3)
} catch {
    print(error.localizedDescription)
}
    
```
</details>
    
## 📖참고문서
[🍎 swift 공식문서 Optional](https://developer.apple.com/documentation/swift/optional)  
[🍏 swift 공식문서 Error Handling](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/errorhandling/)<br>
[🍎 swift 공식문서 enumerated](https://developer.apple.com/documentation/swift/array/enumerated())<br>
[🍏 swift 공식문서 compactMap](https://developer.apple.com/documentation/swift/sequence/compactmap(_:))<br>