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
// 이 때 1983이라는 값이 values에 없다고 하자
std::vector<int>::iterator it = std::find(values.begin(),values.end(), 1983);

// values에 1983이라는 값이 없기 때문에 
// std::find는 values.end()를 반환한다.
// values.end()는 container의 마지막 원소 다음의(미 사용 영역) 반복자이다
// 따라서 values.insert는 내용의 수정으로 보지 않고 삽입으로 볼 수 있다
// 그렇기 때문에 values.insert(it, 1998)의 it는 `수정`을 하고 있지 않다. 

values.insert(it, 1998);
```