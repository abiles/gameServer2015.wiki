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
//c++ 11에서 decltype이 사용되는 예

template<typename Container, typename Index> 
auto authAndAccess(Container& c, Index i) -> decltype(c[i]) // 이런 문법을 trailing return type 이라 한다. 
{
   authenticateUser();
   return c[i];
}

// 이 예에서 auto는 기존의 auto라고 생각 할 수 없다. 
// 이렇게 템플릿 함수의 반환 값으로 auto가 있을 때는 뒤에 trailing return type이 올 것을 
// 가리키고 있다고 생각 해야 한다. 
// 그리고 auto의 타입은 -> 뒤에 있는 식에 의해 결정 된다. 

```
- c++11에서는 single-statement lambda만 리턴 타입을 추론 할 수 있게 한다. 

- c++14에서는 모든 lambda, 모든 function에서 리턴 타입을 추론 할 수 있게 한다. 

- 따라서 c++14에서는 trailing return type을 제거 할 수 있다. 

```c++
template<typename Container, typename Index>
auto authAndAccess(Container& c, Index i) 
{ 
   authenticateUser();
   return c[i];            //c[i]로 리턴 타입을 추론한다. 
}

// 이제 auto는 타입 추론으로 리턴 타입을 결정한다는 것을 나타낸다.
// auto의 타입 추론은 컴파일러에 의해 이루어진다. 
```

- 위 예제에서 return c[i] 부분을 다시 보자
- 


