## 드로어 레이아웃(DrawerLayout)
---
`drawer`라는 단어는 '서랍' 이라는 뜻으로 열리고 닫히는 것처럼 `DrawerLayout`은  **화면의 특정 영역에 숨겨져 있다가 사용자가 액션을 취하면 동적으로 열리고 닫히는 기능을 해주는 레이아웃이다.**<br>
`Navigation Drawer`는 '탐색' '서랍' 이라는 단어가 조합된 용어로 **탐색창이라 부르며 앱에서 제공하는 다양한 기능을 탐색할 수 있도록 도와주는 메인메뉴와 같은 역할을 수행한다.**

### 드로어 레이아웃을 선택한 이유<br>
* 메인화면 액티비티 를 구성하는 UI 중에서 메뉴바와 바텀내비게이션바를 구현해야 했고 이러한 메뉴바와 바텀내비게이션바를 더 보기 좋게 구현할 수 있는 방법을 찾다가 드로어 레이아웃에 상단툴바를 적용할 수 있고 상단툴바에서 내비게이션뷰까지 적용시킬수 있어서 사용하게 되었다.  <br>
바텀내비게이션으로 구현할 경우 하나하나 구현을 해줘야하는 번거로움이 있었는데 드로어 내비게이션은 열리고 닫히는 기능(스와이프)을 직접 하나하나 구현하지 않아도 된다는 장점을 가지고 있어서 선택하게 되었다. 
<br>

### 드로어 레이아웃의 구성<br>
`DrawerLayout`의 열리고 닫히는 기능을 구현하기 위해서는 최소 두개의 자식(Children)이 추가 되어야한다. 하나는 Drawer역할을 수행하는 화면이고, 다른 하나는 Drawer가 닫혀있는 상태에서 표시될 주 화면이다.<br>
![](https://t1.daumcdn.net/cfile/tistory/998C963359E073112C)

어떤 화면이 Drawer로 사용될 것인지는 레이아웃 리소스XML에 기록된 순서와 layout_gravity 속성의 유무로 결정이 된다.
즉, `DrawerLayout`의 첫번째 자식(Children)이 주 화면이 되고, 그 아래에 layout_gravity 속성을 가지는 두번째 자식(Children)이 Drawer로 사용된다.<br>
![](https://t1.daumcdn.net/cfile/tistory/99A2D03359E0731125)<br>

`DrawerLayout`에서 Drawer가 어느 방향에서 열리고 닫힐지는 layout_gravity 값으로 결정이 되고 가로 방향에 대해서만 지정할 수 있다. 즉, layout_gravity="left(start)" 와 layout_gravity="right(end)"값만 사용할 수 있다.
![](https://t1.daumcdn.net/cfile/tistory/99F0E63359E0731124)<br>

일반적으로 `DrawerLayout`에 하나의 Drawer만 사용하지만 양쪽으로 각 방향에 하나씩의 Drawer도 사용할 수 있다.
### 드로어 레이아웃의 기본동작<br>
최초 `DrawerLayout`이 화면에 표시될 때는 , Drawer화면이 표시되지 않고 Drawer화면이 아닌 주 화면만 표시된다. <br>
layout_gravity를 설정한 화면 가장자리에서 시작을 해서 반대 방향으로 쓸어넘기면 이때 스와이프(Swipe)동작이 수행되면서 Drawer 화면이 보여지게 되고 다시 반대로 쓸어넘기거나 Drawer화면이 아닌 다른 화면을 클릭을하면 Drawer화면이 닫히게 된다.
![](https://t1.daumcdn.net/cfile/tistory/998CBF3359E0731205)

### 드로어 레이아웃 메소드 
`DrawerLayout`의 Drawer화면이 기본적으로 스와이프(Swipe)동장을 통해 열리지만, `DrawerLayout`에서 제공되는 함수를 호출하면 외부의 버튼이나 메뉴를 통해 열리거나 닫히게 할 수 있다. 여는 메소드 openDrawer() 와 닫는 메소드 closeDrawer를 사용하면 자바코드를 사용해서 열고 닫을 수 있다.<br>

**파라미터 종류와 갯수에 따라 구분된 openDrawer()**

| 리턴타입 | 함수 | 설명 |
| :---: | :------ | :------ | 
| void | openDrawer (View drawerView, boolean animate) | drawerView 열기. animate에 따라 애니메이션 결정(API Level 24.0.0이상) |
| void | openDrawer(View drawerView) | 애니메이션과 함께 drawerView 열기. | 
| void | openDrawer(int gravity) | 지정된 Drawer를 gravity 방향에서 애니메이션과 함께 열기. |
| void | openDrawer(int gravity, boolean animate) | 지정된 Drawer를  gravity 방향에서 열기. animate에 따라 애니메이션 여부 결정. (API Level 24.0.0이상) |

**파라미터 종류와 갯수에 따라 구분된 closeDrawer()**

| 리턴타입 | 함수 | 설명 |
| :---: | :------ | :------ | 
| void | closeDrawer (View drawerView, boolean animate) | drawerView를 애니메이션과 함께 닫기.(API Level 24.0.0이상) |
| void | closeDrawer(View drawerView) | 애니메이션과 함께 drawerView 닫기. | 
| void | openDrawer(int gravity) |gravity 방향에 있는 Drawer를 애니메이션과 함께 닫기. |
| void | openDrawer(int gravity, boolean animate) | gravity 방향에 있는 지정된 Drawer닫기. animate에 따라 애니메이션 여부 결정. (API Level 24.0.0이상) |
| void | openDrawer() | 현재 열려있는 모든 Drawer를 애니메이션과 함께 닫기. | 

**Ex)**<br>
left에 지정된 Drawer 열기 <br>
`drawer.openDrawer(Gravity.LEFT);`<br>
left에 지정된 Drawer 닫기<br>
`drawer.closeDrawer(Gravity.LEFT);`<br>


--------
내용 및 그림 참조 : ( [https://recipes4dev.tistory.com/139](https://recipes4dev.tistory.com/139))