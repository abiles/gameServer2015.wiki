```c++
class Polynomial 
{
  public:
  using RootsType = std::vector<double>; 
  RootsType roots() const; // 제곱근을 구하는 함수
  …

class Polynomial {
public:using RootsType = std::vector<double>;

RootsType roots() const
{
  // 아직 한번도 계산 안했다면 계산합니다
  if (!rootsAreValid) 
  { 
    // 여기에 계산과 관련된 코드가 있다고 합시다
    // 매우매우 비싼 연산입니다
    ... 

    rootsAreValid = true;
  }
  return rootVals;
}

private: 
  mutable bool rootsAreValid{ false }; 
  mutable RootsType rootVals{}; 

};
```


```c++
//nagle 알고리즘

#include <winsock2.h>

// ```

int opt_val = 1; // 내가 변경하고자 하는 opt을 TRUE로 설정할 때 사용

setsockopt(socket // 설정하고자 하는 socket
         , IPPROTO_TCP // 프로토콜 레벨
         , TCP_NODELAY // NAGLE 알고리즘을 사용하지 않겠다
         , (void*)&opt_val // 앞서 1을 넣었으므로 NO_DELAY가 적용된다. 
                           // 0을 넣었다면 NAGLE 알고리즘이 적용
                           // 기본적으로 SOCKET은 NAGLE 알고리즘이 적용되어 있다
         , &opt_len);
```

```c++
rc = WSAAsyncSelect(s, hWnd, wMsg1, FD_READ | FD_WRITE);

rc = WSAAsyncSelect(s, hWnd, wMsg1, FD_READ);
rc = WSAAsyncSelect(s, hWnd, wMsg2, FD_WRITE);
```

```c++

// C++98일 경우

std::vector<int> values;
…
// 이 때 1983이라는 값이 values에 없다고 합시다
std::vector<int>::iterator it = std::find(values.begin(),values.end(), 1983);

// values에 1983이라는 값이 없기 때문에 
// std::find는 values.end()를 반환합니다
// values.end()는 container의 마지막 원소 다음의(미 사용 영역) 반복자이다
// 따라서 values.insert는 내용의 수정으로 보지 않고 삽입으로 볼 수 있다
// 그렇기 때문에 values.insert(it, 1998)의 it는 `수정`을 하고 있지 않다. 

values.insert(it, 1998);


// 컴파일 되지 않습니다

// 아래 쪽에서 쉽게 사용하기 위해 typedef를 해두었습니다
typedef std::vector<int>::iterator IterT; 
std::vector<int>::const_iterator ConstIterT; 

std::vector<int> values;
…
ConstIterT ci =
std::find(static_cast<ConstIterT>(values.begin()), // 각각을 캐스팅 했습니다
          static_cast<ConstIterT>(values.end()),
          1983);

// 컴파일 되지 않습니다
values.insert(static_cast<IterT>(ci), 1998); 

// const_iterator를 iterator로 변환 방식이 존재하지 않습니다
// 이는 static_cast를 써도 불가능 합니다
// reinterpret_cast로도 불가능합니다
// c++11에서도 불가능한데, const_iterator에서 iterator로의 변환은
// 정말 그래야 하는 경우가 아니라면 바꿔서는 안되기 때문입니다
// 어떤 방식으로 변환할 수는 있겠으나
// 명확하지도, 어느 곳에나 적용가능한 것도 아닙니다

```

```C++
// C++11

std::vector<int> values; 
…

// cbegin과 cend를 사용하고 있습니다
auto it = std::find(values.cbegin(),values.cend(), 1983); 

// 이제 인자로 const_iterator도 받습니다
values.insert(it, 1998);
```


```c++
// C++14
// C++11에서는 비멤버함수로 begin()과 end()를 추가했습니다
// 하지만 cbegin(), cend()등은 C++14에서 추가 되었습니다

template<typename C, typename V>
void findAndInsert(C& container, const V& targetVal, const V& insertVal) 
{ 
  using std::cbegin; 
  using std::cend;
 
  // 여기서 cbegin과 cend가 비멤버함수임을 주목해서 봐야 합니다
  // 비멤버함수은 cbegin과 cend를 통해서 Container에 관계없는
  // const_iterator를 획득할 수 있게 되었습니다
  auto it = std::find(cbegin(container), cend(container), targetVal);

  container.insert(it, insertVal);
}
```

```C++
template <class C>
auto cbegin(const C& container)->decltype(std::begin(container))
{
  return std::begin(container); // 아래에서 자세하게 설명
}
```