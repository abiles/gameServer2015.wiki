# Item 3 : decltype 이해하기

- decltype은 타입을 말해준다. 

- decltype의 직관적인 이해는 다음 예제를 통해 가능하다

```c++
const int i = 0;  //decltype(i)는 const int

bool f(const Widget& w); //decltype(w)는 const Widget&
                         //decltype(f)는 bool(const Widget&)

if(f(w)) ... //decltype(f(w))는 bool
```
- decltype은 ()안에 들어온 인자의 타입을 직관적으로 말해준다. 

## decltype의 사용 

- decltype은 함수의 반환 타입이 함수의 매개 변수 타입에 의해 결정되는 함수 템플릿에서 많이 사용된다. 

```c++
//decltype이 사용되는 예

template<typename Container, typename Index> 
auto authAndAccess(Container& c, Index i) -> decltype(c[i]) 
{
   authenticateUser();
   return c[i];
}

