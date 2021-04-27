# n으로 표현

``` c++

#include <iostream>
#include <vector>
#include <algorithm>
#include <string>
#include <vector>
#include <set>
using namespace std;

int doubleN(int N, int i) {
   int result = N;
   for (int t = 1; t <= i; t++) {
      result = result * 10 + N;
   }
   return result;
}
int solution(int N, int number) {
   if (N == number) return 1;
   vector<set<int>> mem(8);
   mem[0].insert(N);
   for (int k = 1; k < 8; k++) {         // n은 8개까지 있음
      for (int i = 0; i < k; i++) {      //
         for (int j = 0; j < k; j++) {
            if (i + j + 1 != k) continue;   // k개 일때 i+j+1의 n은 k개 있어야 함
            for (int a : mem[i]) {
               for (int b : mem[j]) {
                  mem[k].insert(a+b);               // 더하기
                  if (a-b > 0) mem[k].insert(a-b);   // 빼기는 양수만
                  mem[k].insert(a*b);               // 곱하기
                  if (a/b > 0) mem[k].insert(a/b);   // 나누기 0제외 양수만
               }
            }
         }
      }
      mem[k].insert(doubleN(N, k));
      if (mem[k].count(number)) return k + 1;
   }
   return -1;
}
``` 

# 설탕배달

https://www.acmicpc.net/problem/2839

``` c++ 

#include<iostream>
using namespace std;
int main(){
   int a;
   int count = 0;
   cin >>  a;

   while(a > 0){      // 무거운것부터 빼면서 세기
      if(a % 5 == 0){
         a -=5;
         count++;
      }
      else if(a % 3 ==0){
         a -=3;
         count++;
      }
      else if(a > 5){
         a -=5;
         count++;
      }
      else{
         count = -1;
         break;
      }

   }
   cout << count << endl;
}

```