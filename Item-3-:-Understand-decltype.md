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

## decltype의 함수에서의 사용

### 일반적인 개념 및 사용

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

- single-statement lambda는 statement가 lambda의 실행되는 함수 부분을 말하는 것으로 보아 
  실행 구문이 한 개인 lambda를 말하는 듯 하다. 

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

- operator[]가 쓰이면 대부분 리턴 타입은 T&가 된다. 

- item 1에서 다룬 것을 상기해 보면 여기서 auto는 복사 값이 되기 때문에 T&가 아니라 T를 복사하게 된다. 

- 이게 문제가 되는 상황을 살펴 보자

```c++
std::deque<int> d;
…
authAndAccess(d, 5) = 10; 
// 사용자가 원한 리턴값은  return d[5] 이다.
// 여기에 10을 넣으려고 할 때, 컴파일 에러가 생긴다. 

// 이는 우리의 의도와 맞지 않다. 우리의 의도처럼 auto가 작동 하도록 예제를 고쳐보자. 

template<typename Container, typename Index>
decltype(auto) authAndAccess(Container& c, Index i) 
{ 
   authenticateUser();
   return c[i];            //c[i]로 리턴 타입을 추론한다. 
}

// decltype을 이용해서 c[i] 그대로의 타입을 반환해 줄 수 있게 되었다. 
```

### 완성 및 사용

- 앞서 살펴본 decltype을 함수에서 사용 하는 예가 다루지 못한 부분이 있다. 

```c++
template<typename Container, typename Index>
decltype(auto) authAndAccess(Container& c, Index i) 
{
    authenticateUser();
    return c[i];           
}

// 이 템플릿 함수에서 리턴 값이 const가 아닌 참조일 때,
// 사용자는 컨테이너 내부의 값을 수정할 수 있다. 
// 하지만 rvalue 값은 이 함수를 통해서 전달 될 수 없다.
// (const lvalue 참조가 아니기 때문에)
// rvalue 값도 동시에 다룰 수 있도록 함수를 고치는 것이 최종 목적이 되었다. 
```

- rvalue를 사용하는 예제는 아래와 같다. 
```c++
std::deque<std::string> makeStringDeque(); // 팩토리 함수


auto s = authAndAccess(makeStringDeque(), 5); 

// makeStringDeque()의 반환값이 rvalue라서 함수가 작동하지 않는다. 
// 이런 사용을 위해서는 함수가 lvalue와 rvalue 모두 다룰 수 있도록 해야한다. 
```

- 오버로딩을 하지 않고 한 번에 lvalue와 rvalue 모두를 다루는 법은 universal reference를 사용하는 것이다. 

- 바뀐 함수는 다음과 같다

```c++
//c++14 스타일 완성형

template<typename Container, typename Index> 
decltype(auto) authAndAccess(Container&& c, Index i) //c가 universal reference
{
   authenticateUser();
   return std::forward<Container>(c)[i]; //std::forward의 사용 (Item 25에서 설명)
   // 일단 std::forward는 rvalue는 rvalue로 lvalue는 lvalue로 만들어 준다고 생각하자.
}

```
- 위의 예제는 c++14에서 가능하다. c++11에서의 예제는 다음과 같다

```c++
//c++11 스타일 완성형

template<typename Container, typename Index> 
auto authAndAccess(Container&& c, Index i) -> decltype(std::forward<Container>(c)[i])
{
   authenticateUser();
   return std::forward<Container>(c)[i];
}

```

## decltype의 변수에서의 사용

- 예를 통해 알아 보자 

```c++

Widget w;

const Widget& cw = w;

auto myWidget1 = cw;  // Widget myWidget1 = cw;

decltype(auto) myWidget2 = cw; // const Widget& myWidget2 = cw;

```

## decltype과 ()와의 관계

```c++
int x = 0;

decltype(x) // int 

decltype((x)) // int&

//()를 사용하면 lvalue의 경우 &를 붙이게 된다. 

decltype(auto) f()
{
  int x = 0;
  …
  return (x); // decltype((x))는 int&, 따라서 f는 int&를 반환 한다.
              // 지역 변수의 참조를 반환하므로 의도된 상황이 아니라면 
              // 연출되서는 안되는 상황이다. 
}

```