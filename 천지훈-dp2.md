
# 공통문제: "N으로 표현"

```
#include <string>
#include <vector>
#include <set>
#include <algorithm>
#include <cmath>
using namespace std;

int solution(int N, int number) {
    int answer = 0; 
    
    //"N"*(i+1)로 초기화
    vector<set<int>> arr(8);
    for(int i = 0; i < 8; i++){
        int n = 0;
        int digit = i+1;
        while(digit > 0){
            digit--;
            n += N*pow(10, digit);
        }
        arr[i].insert(n);
    }
    //[DP] 사칙연산으로 가능한 숫자 모두 확인
    for(int i = 1; i < 8; i++){
        for(int j = 0; j<i; j++){
            for(auto &x : arr[j]){
                for(auto &y : arr[i-j-1]){
                    arr[i].insert(x+y);
                    arr[i].insert(x*y);
                    arr[i].insert(x-y);
                    if(y!=0) arr[i].insert(x/y);
                }
            }
        }
        //number가 있는지 확인
        if(arr[i].find(number) != arr[i].end()){
            return i+1;
        }
    }
    //1부터 8까지 중에 return 없을시 -1 return
    return -1;
}
```

# 개인문제: "지그재그서기" https://www.acmicpc.net/problem/1146

```
#include<bits/stdc++.h>
using namespace std;

int n, dp[100][100];

int count(int left, int right){
	if(left + right == 0) return 1;
	int &ret = dp[left][right];
	if(ret != -1) return ret;

	ret = 0;
	if(right == 0) return ret;
	for(int i=0; i<right; i++)
		ret += count(right-1-i, left+i) % 1000000;
	return ret % 1000000;
}

int main(){
	cin >> n;
	if(n==1){
		cout << 1;
		return 0;
	}
	memset(dp, -1, sizeof(dp));
	int ans = 0;
	for(int i=0; i<n; ++i){
		ans += count(i, n-i-1) % 1000000;
		ans += count(n-i-1, i) % 1000000;
	}
	cout << ans % 1000000;
}
```