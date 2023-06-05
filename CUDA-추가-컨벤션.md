# 코드 컨벤션
## 간접 호출과 직접 호출
보통 전체적인 흐름은 .cpp에 작성이 되고 쿠다 연산을 활용하는 코드는 .cu에 작성하게 된다.  
이 때문에 .cpp에서 커널 콜을 간접적으로 하는 상황이 생길 수 있다.  

간접 콜 등의 이유로 동일한 기능을 하는 함수가 있을 경우,  
호스트 쪽에서 호출하지 않는 코드, 또는 디바이스에서만 사용하는 함수는 "__"를 붙여 구분한다.  

``` cpp
// 실제 디바이스에서 호출되는 커널 콜이므로 __ 붙임.
__global__ void __foo() {
    // your code here.
}

// 호스트 간접 호출용이므로 __ 붙이지 않음.
void foo() {
    // your code here.
}
```

위와 같이 이름이 겹치는 경우 함수 이름 앞에 __를 붙여 구분한다.  

## 디바이스 메모리 관리
디바이스 메모리 할당 등은 Thrust를 이용해 최대한 호스트 코드 쪽에서 수행한다.  
디바이스 메모리를 다루는 간접 콜은 인수로 호스트 메모리를 받아 이를 복사하는 것이 아닌,  
처음부터 디바이스 메모리를 인수로 받는다.  

``` cpp
__global__ void __foo(int* arr, size_t count) {
    // do something with device memory.
}

// 호스트 메모리르 받아 이를 디바이스로 복사. (X)
__global__ void foo(thrust::host_vector<int>& h_vec) {
    thrust::host_vector<int> d_vec(h_vec);
    __foo<<<1, 1>>>(thrust::raw_pointer_cast(d_vec.data(), d_vec.size()));
}

// 디바이스 메모리를 받아 이를 바로 전달. (O)
__global__ void foo(thrust::device_vector<int>& d_vec) {
    __foo<<<1, 1>>>(thrust::raw_pointer_cast(d_vec.data(), d_vec.size()));
}
```

# 참고
## .cpp파일과 .cu 파일
nvcc 컴파일러는 .cpp 파일은 .cpp 컴파일러로 .cu 파일은 nvcc로 컴파일한다.  
즉, .cpp 파일에서 어떤 방법으로든 커널을 호출하거나 디바이스 메모리를 직접적으로 다루는 함수를 정의할 수 없다.    

한 가지 예로 디바이스 메모리를 할당하는 것은 .cpp에서 가능하나,  
이를 접근하는 연산은 불가능하다.  

``` cpp
// main.cpp

int main() {
    int* d_arr;
    cudaMalloc(&d_arr, 10 * sizeof(int));    // 할당 연산, 가능.

    d_arr[0] = 10;    // 접근 연산, 불가능.
}
```

비슷하게 Thrust 라이브러리를 사용할 때에도 메모리에 접근하여 특정 연산을 수행하는 함수는 호출하지 못한다.  

``` cpp
// main.cpp

int main() {
    std::vector<int> arr(10);
    thrust::device_vector<int> d_arr(arr);    // 할당 연산, 가능.

    thrust::sort(d_arr.begin(), d_arr.end());    // 접근 연산, 불가능.
}
```

위의 코드에서 불가능 주석이 달린 코드는 .cu에서 정의할 수 있다.  

``` cpp
// main.cpp

#include "sub.h"

int main() {
    std::vector<int> arr(10);
    thrust::device_vector<int> d_arr(arr);    // 할당 연산, 가능.

    foo(d_arr);    // .cu에 정의된 함수를 간접 콜, 가능.
}

// sub.h

int foo(thrust::device_vector<int>& d_arr);

// sub.cu

int foo(thrust::device_vector<int>& d_arr) {
    thrust::sort(d_arr.begin(), d_arr.end());    // .cu에서 정의, 가능.
}
```