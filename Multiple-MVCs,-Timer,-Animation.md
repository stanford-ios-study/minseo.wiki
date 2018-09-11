# Lecture07 - Multiple MVCs, Timer, Animation

- Multiple MVCs
  - Tab Bar, Navigation and Split View Controllers
  - Demo: Theme Chooser in Concentration
- Timer
- Animation
  - UIViewPropertyAnimator
  - Transitions

---------------------

## Multiple MVCs

- UITabBarController
- UISplitViewController
- UINavigationController



## UITabBarController

![image](https://user-images.githubusercontent.com/11355455/45363968-e3f63f00-b613-11e8-933c-32bafb14049a.png)

````swift
var tabBarItem: UITabBarItem!
````

- 각 tab 에 다른 MVC가 포함됨
- tab은 5개 정도가 좋다.
- 위 탭바컨트롤러에선 5개의 MVC가 있다. 
  - 하나는 TabBarController 그 자체
  - 나머지 네개는 컨트롤러의 뷰 역할을 하는 MVC - 클릭하면 해당 MVC로 전환한다.


## UISplitViewController
<img width="600" src="https://user-images.githubusercontent.com/11355455/45364097-3899ba00-b614-11e8-81f4-9f8092193144.png">

- 왼쪽이 master, 오른쪽이 detail
- master가 detail에 영향을 준다.
- ipad 또는 iphone plus 만 가능.



## UINavigationController

![image](https://user-images.githubusercontent.com/11355455/45364211-86162700-b614-11e8-9b9e-d96648a0df51.png)

- **navigationItem** property 

  - 제목표시줄에 넣을 수 있는 제목, 각종 버튼 등...

- **toolbarItems** property 

  - 뷰 컨트롤러의 변수를 사용해서 툴바아이템도 MVC카드처럼 사라지거나 나타나게 할 수 있다.

- 카드 스택처럼 쌓아올리는 구조 (back 버튼을 누르면 실제로 힙에서 사라짐)

- Settings가 있는 top area는 MVC의 일부가 아니지만, 밑의 내용은 가장 위에 있는 MVC카드에 의해 결정된다.

- Settings, General Settings, Accessibility, Larger Text => 이제 스택에 총 4개의 MVC가 있다. => 결국 총 다섯 개의 MVC가 있다는 것.



### 어떻게 작동하는가

MVC의 관점에서 볼 때 NavigationController가 뒤에서 어떻게 작동하는가



![image](https://user-images.githubusercontent.com/11355455/45364719-d2ae3200-b615-11e8-921b-2d630accbcb1.png)

1. 더 많은 API나 UI가 있는데, 화면에 맞지않아 다른 화면으로 넘어간다.



![image](https://user-images.githubusercontent.com/11355455/45364725-d9d54000-b615-11e8-8009-eb0ed2866cb0.png)

2. 그러기 위해선 UI를 제어하는 MVC를 하나 더 만들어야 하며, UINavigationController를 사용할 수 있다.



![image](https://user-images.githubusercontent.com/11355455/45364743-e5286b80-b615-11e8-8e8f-6b7ca1653808.png)

3. 네비게이션 컨트롤러는 rootViewController를 설정함으로써, 여러 MVC  중 하나를 화면에 표시할 수 있다.



![image](https://user-images.githubusercontent.com/11355455/45364754-eb1e4c80-b615-11e8-80b8-0aaf5bae52b0.png)

4. 그 MVC가 뷰의 일부에 해당된다. 
5. 그 다음에, 무언가와 상호작용하면 다른 MVC로 이동하여 스택에 추가할 수 있다. (이전의 MVC는 아직 스택에 남아있다. -> back 버튼으로 돌아갈 수 있음)

### 

### Navigation Controller의 일반적인 작동방식 

새 MVC를 만들면 스택 위에 얹고, 스택 위에서 MVC를 뺄 땐 버린다.



### Accessing the sub-MVCs

- viewController 변수를 통해 세 가지 MVC에 접근한다.

````swift
var viewController: [UIViewController]? {get set}
````

1. for a tab bar : 왼쪽 -> 오른쪽 순차적인 배열
2. for a split view : [0]은 master, [1]은 detail
3. for a navigation controller : [0]은 rootController, 나머지는 순차로



- 현재 화면이 어떤 컨트롤러 위에 있는지 알려준다. what you are in!

````swift
var tabBarController: UITabBarController? {get}
var splitViewController: UISplitViewController? {get}
var navigationController: UINavigationController? {get}
````



## Pushing/Popping

Navigation Controller의 API

```swift
func pushViewController(_ vc: UIViewController, animated: Bool) 
func popViewController(animated: Bool)
```

스택에 넣고(push) 빼기(pop)



## Wiring up MVCs : 스토리보드에 연결하자

![image](https://user-images.githubusercontent.com/11355455/45365578-c5924280-b617-11e8-9e3b-ddabf2db689b.png)

SplitViewController는 원래 아이폰에 사용할 수 없다. 
네비게이션 컨트롤러를 embed하면 아이폰에선 네비게이션 컨트롤러로, 아이패드에선 스플릿뷰로 컨트롤러로 자동 적용된다.

따라서, Navigation Controller 가 마스터가 되었고, 원래 마스터였던 것은 네비게이션 컨트롤러의 root가 된다.
그래서 마스터에 제목 붙일 수도 있다.

주의할 점은, 스플릿뷰의 마스터가 더이상 계산기가 아니라, 네비게이션 컨트롤러라는 것. 
계산기 찾으려면 마스터(NC)의 root로 들어가야 함.



## Segues - Create a New Instance MVC

언제나 새로은 MVC를 만든다.

### 세그웨이의 세 가지 종류

#### 1. Show Segue 

- 내부에서 작동하며, 새 MVC가 스택의 맨 위에 얹어짐

#### 2. Show Detail

- 스플릿뷰에서 작동하며, 오른쪽을 바꾼다.

#### 3. Modal Segue

- 화면 전체를 차지한다.
- 탭바, 네비게이션바, 스플릿뷰 컨트롤러와는 다르게 화면 전체를 MVC로 바꾼다.
- 일반적으로 잘 안쓴다. 
- why? 사용자가 보았을 때 그 MVC만 활성화 된 것처럼 보이기 때문이다. 가끔 쓸 때도 있다.

#### 4. Popover Segue

- 모달과 비슷하지만 팝업이 뜬다. 
- 그러나 여전히 배경은 회색으로 팝업 외의 나머지 공간에서 상호작용이 불가하다.



## ⭐️⭐️⭐️Segues always create a new instance of an MVC

세번이나 뉴..얼마나 중요한겨.. 왕왕 중요하다. 
전에 사용한 MVC를 다시 사용하지 않는다.
굳이 사용하고 싶다면 Demo를 참고.

- back 버튼을 누르는 것은 segue가 아니다. 원래 있던 것.

- 스토리보드에서 확인할 수 있는 파란색 실선은 인스펙터에서 조사 가능하다.
- 주로 문자열로 고유 식별자를 정한다. 익것을 통해 코드에서 이름으로 언급이 가능하다.

- 사실 스토리보드의 모든 것은 이름으로 언급 가능하다. 
  좋은 점이라면, 동일한 이름을 코드에 사용하는 한, 한 스토리보드에서 다른 스토리보드로 복사가 가능하여, 작업상 유연하다.

- ### important use of the identifier : preparing for a segue

  1. 수동(코드)으로 세그웨이 실행
  2. **세그웨이로 만들 MVC를 준비하는 용도**






































































## Demo : Concentration Theme Chooser

## Timer

## Animation

### 
