## 👨‍💻 UML
>UML을 바탕으로 코드를 작성할 수 있다.


### 👨‍🔬 Todo 1

<details>
<summary> 제공된 클래스 다이어그램 을 해석해 타입간의 관계를 파악해보고,
파악한 내용을 바탕으로 타입을 코드로 작성해봅시다.
</summary>
    
```swift
enum CoffeeMenu {
    case americano
    case latte
    
    var price: int {
        
    }
}

class Person {
    let name: String
    var money: Int
    var coffee: Coffee?
    
    init(name: String, money: Int) {
        self.name = name
        self.money = money
    }
    
    func buy(_ menu: CoffeeMenu, at shop: CoffeeShop) {
        
    }
}

class Coffee {
    var kind: CoffeeMenu
    var amount: Int = 1
    
    init(kind: CoffeeMenu) {
        self.kind = kind
    }
}

class CafeManager: Person {
    func brew(_ menu: CoffeeMenu) {
        
    }
}

class CoffeeShop {
    var manager: CafeManager
    
    init(manager: CafeManager) {
        self.manager = manager
    }
    
    func order(_ menu: CoffeeMenu) {
        
    }
}
```
    
</details>

### 👨‍🔬 Todo 2
    
<details>
<summary> 제공된 시퀀스 다이어그램 을 해석해 객체간의 소통 방식을 확인해보고,
파악한 내용을 바탕으로, 타입의 인스턴스를 생성하고, 메서드를 호출해봅시다.
</summary>

```swift
enum CoffeeMenu {
    case americano
    case latte
    
    var price: Int {
        switch self {
        case .americano:
            return 35000
        case .latte:
            return 40000
        }
    }
}

class Person {
    let name: String
    var money: Int
    var coffee: Coffee?
    
    init(name: String, money: Int) {
        self.name = name
        self.money = money
    }
    
    func buy(_ menu: CoffeeMenu, at shop: CoffeeShop) {
        if menu.price <= self.money {
            self.money -= menu.price
            print("\(self.money)남음")
            shop.order(menu)
        } else {
            print("잔액이 부족합니다.")
        }
    }
}

class Coffee {
    var kind: CoffeeMenu
    var amount: Int = 1
    
    init(kind: CoffeeMenu) {
        self.kind = kind
    }
}

class CafeManager: Person {
    func brew(_ menu: CoffeeMenu) {
        self.money += menu.price
        print("\(menu) 나왔습니다.")
    }
}

class CoffeeShop {
    var manager: CafeManager
    
    init(manager: CafeManager) {
        self.manager = manager
    }
    
    func order(_ menu: CoffeeMenu) {
        manager.brew(menu)
    }
}

var camper2 = CafeManager(name: "uemu", money: 300000)
var cafe = CoffeeShop(manager: camper2)
var camper = Person(name: "Kiseok", money: 120000)
Camper.buy(CoffeeMenu.americano, at: cafe)
Camper.buy(CoffeeMenu.americano, at: cafe)
Camper.buy(CoffeeMenu.latte, at: cafe)
Camper.buy(CoffeeMenu.americano, at: cafe)
// 85000남음
// americano 나왔습니다.
// 50000남음
// americano 나왔습니다.
// 10000남음
// latte 나왔습니다.
// 잔액이 부족합니다.
    
```
    
</details>

    
## 📖참고문서
[🍎 위키백과 통합 모델링 언어](https://ko.wikipedia.org/wiki/%ED%86%B5%ED%95%A9_%EB%AA%A8%EB%8D%B8%EB%A7%81_%EC%96%B8%EC%96%B4)<br>
[🍏 UML: 클래스 다이어그램과 소스코드 매핑](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/protocols/](https://www.nextree.co.kr/p6753/))
