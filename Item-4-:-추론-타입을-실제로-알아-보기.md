#Item 4: 추론 타입을 실제로 알아보기

- item 1,2,3을 통해 알게 된 여러 추론의 내용을 실제로 눈으로 확인하는 방법에 대해 이야기한다. 

## IDE Editors

- 그냥 프로그램이 보여줄 수 있다. 

```c++
const int x = 0;

auto y = x; // IDE님께서 친히 auto는 const int 라 하셨다
auto z = &x; // IDE님께서 친히 auto는 const int& 라 하셨다

// IDE 내부의 컴파일러가 auto의 값을 추론해 준다. 
// 복잡하지 않은 경우에 가능
```

## Compiler 진단술

- 우리가 알고자 하는 type을 컴파일 문제를 발생시키는 방식으로 사용하는 것

- 에러 메세지를 통해서 가시적인 type 정보를 알아낼 수 있다. 

```c++
template<typename T> // 선언만 해놓기
class TD; 

// 객체를 만들어 낼 정의 부분이 없기 때문에 위의 템플릿으로
// 객체를 만들어 내려고 할 때 error가 발생한다. 

// 하나의 예로 
TD<decltype(x)> xType; // <- 이렇게 선언하면

// error: aggregate 'TD<int> xType' has incomplete type and
// cannot be defined <- 이런 error 메세지가 뜨고
// 여기서 x의 타입이 int라는 것을 가시적으로 알 수 있다.
```

## Runtime Output

- 실행 시간에 타입을 추론하는 방법이다. 

- typeid() 연산자를 이용해서 printf나 std::cout으로 type을 출력한다. 

```c++
// 사용 방식
class Base {
public:
   virtual void vvfunc() {}
};

class Derived : public Base {};

using namespace std;
int main() {
   Derived* pd = new Derived;
   Base* pb = pd;
   cout << typeid( pb ).name() << endl;    //prints "class Base *"
   cout << typeid( *pb ).name() << endl;   //prints "class Derived"
   cout << typeid( pd ).name() << endl;    //prints "class Derived *"
   cout << typeid( *pd ).name() << endl;   //prints "class Derived"
   delete pd;
}
```

## 좀 더 복잡한 내용으로 들어가서 템플릿이 사용된 타입을 출력할 때 일어나는 일

```c++
// 복잡한 예제 소개

template<typename T> // template function to
void f(const T& param); // be called

std::vector<Widget> createVec(); // factory function

const auto vw = createVec(); // init vw w/factory return

if (!vw.empty()) {
   f(&vw[0]); // call f
   …          // 이 함수가 불린 상황에서 타입을 어떻게 출력하는지 앞으로 살펴볼 것이다. 
}
```

- 다시 한번 말하지만 위의 예제에서 함수 f(&vw[0])가 불린 상황에서 어떻게 타입을 출력하는지 살필 것이다.
 

###  일반적으로 typeid를 쓰는 경우

```c++
template<typename T>
void f(const T& param)
{
using std::cout;

cout << "T = " << typeid(T).name() << '\n';          // T = class Widget const *
cout << "param = " << typeid(param).name() << '\n';  // param = class Widget const *

}
// 옳지 않은 타입 추론이다. 
// 왜냐하면 typeid 연산자는 template 함수로 값에 의한 전달이 이루어진다는 가정하에
// T와 param을 결정 하기 때문에 
// 원래라면 param의 타입은 class Widget const* const& 

```



### f(&vw[0])에 대해서 boost 라이브러리를 사용하는 경우

```c++

#include <boost/type_index.hpp>

template<typename T>
void f(const T& param)
{
   using std::cout;
   using boost::typeindex::type_id_with_cvr;
   
  cout << "T = "<< type_id_with_cvr<T>().pretty_name()<< '\n';  // show T
 
  cout << "param = "<< type_id_with_cvr<decltype(param)>().pretty_name()<< '\n'; // show param's type
…
}

T = class Widget const *
param = class Widget const * const &

// 값에 의한 복사로 생각하지 않기 때문에 정확한 내용을 출력한다. 
```





