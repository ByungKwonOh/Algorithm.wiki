
# DP

## 공통문제 - 동물원

```
#include <cstdio>
using namespace std;

#define MOD 9901

int main() {

    int N, i, ans;
    scanf("%d", &N);
    int dp[N+1][3];

    dp[1][0] = 1, dp[1][1] = 1, dp[1][2] = 1;
    
    for (i = 2; i <= N; i++) {
        dp[i][0] = (dp[i-1][0] + dp[i-1][1] + dp[i-1][2]) % MOD;
        dp[i][1] = (dp[i-1][0] + dp[i-1][2]) % MOD;
        dp[i][2] = (dp[i-1][0] + dp[i-1][1]) % MOD;
    }

    ans = (dp[N][0] + dp[N][1] + dp[N][2]) % MOD;
    printf("%d\n", ans);
    return 0;
}
```

## 개인문제 - 퇴사

```
// 문제: https://www.acmicpc.net/problem/14501

#include <iostream>
#define max_int 16

using namespace std;

int n, t[max_int], p[max_int], d[max_int], result;

int max(int a, int b){
    return a > b ? a : b;
}

int main(){
    scanf("%d", &n);
    for(int i=1; i<=n; i++){
        scanf("%d %d", &t[i], &p[i]);
    }

    for(int i=1; i<=n + 1; i++){
        for(int j=1; j<i; j++){
            d[i] = max(d[i], d[j]);
            if(j + t[j] == i){
                d[i] = max(d[i], d[j] + p[j]);
            }
        }
        result = max(result, d[i]);
    }
    printf("%d\n", result);
}

/* 틀린코드 */
int main(){
    int n; int t; int p;
    cin >> n;

    int* arrDay = new int[n];
    int* arrPrice = new int[n];
    for(int i=0; i<n; i++){
        cin >> t;
        arrDay[i]=t;
        cin >> p;
        arrPrice[i]=p;
    }
    
    int max=0;
    for(int idx=0; idx<n; idx++){
        int price=0;
        while(true){
            if(arrDay[idx]>n-idx) break;
            price+=arrPrice[idx];
            idx+=arrDay[idx];
        }
        if(max<price) max=price;
    }
    cout<<max<<endl;
    return 0;
}
```