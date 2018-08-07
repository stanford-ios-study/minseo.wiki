## Lecture 02. Model View Controller (MVC)

### What is MVC?

iOS 개발할 때 항상 염두해야 하는 디자인 패턴.

1. **Model**
   - What : 앱에서 '무엇'에 해당하는 객체 (ex. 카드가 매치되는지, 언제 카드를 뒤집어야 하는지.)
   - UI와 독립적인 객체
2. **Controller**
   - How : 그 무엇이 '어떻게' 화면에 나타나는가
   - 모델의 정보를 해석하고 구성해서 뷰에게 주고, 뷰의 사용자와의 상호작용을 모델에게 해석해주는 역할
3. **View**
   - Controller의 minions
   - UIButton, UIViewController 와 같이 보통 UI 요소들과 관련된 것
   - Controller의 통제를 받게 됨 (컨트롤러가 모델과 통신하여 앱에서 어떤 것을 UI에 가져오도록 함)



### MVC Communication 

<img width="700" alt="mvc" src="https://user-images.githubusercontent.com/11355455/43761288-9fba6d7c-9a5f-11e8-8c56-2a0dda6dbda1.png">

**Controller -> View** : 직접 접근

- outlet을 이용하여, 원하는 것을 UI에 노출시킬 수 있다.

**Controller -> Model** : 직접 접근

-  사용자에게 '무엇'을 보여주어야 하는 Controller는 Model에 직접 접근한다.

**Model <-> View** : 서로의 커뮤니케이션은 불가능하다.

- Model는 UI에 독립적인데, View는 UI에 의존한다.
- 뷰는 버튼이나 슬라이드처럼 일반적인 객체들이므로, 모델의 '무엇'에 대해 알 수 없다. 

**View -> Controller** : 구조적으로 접근

- target(C)-action(V) : 사용자의 행위에 따라 필요한 함수를 호출하는 블라인드 커뮤니케이션 구조

  ​	ex) 컨트롤러에 touchCard() 메소드를 만들고, UIButton은 액션을 가지고 버튼이 눌러질 때마다 타겟을 호출한다.