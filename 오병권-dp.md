
# DP

## 공통문제 - 동물원

```java

public class Main {
  public static final int n = 100000;

  public static void main(String[] args) throws IOException {
      BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
      int row = Integer.parseInt(br.readLine());
      int dp[][] = new int[row][3];

      if(row > n){
          throw new ArrayIndexOutOfBoundsException("범위 초과");
      }

      //init
      dp[0][0] = 1;
      dp[0][1] = 1;
      dp[0][2] = 1;
      for(int i = 1; i < row; i++){
          dp[i][0] = (dp[i - 1][0] + dp[i - 1][1] + dp[i - 1][2]) % 9901;
          dp[i][1] = (dp[i - 1][0] + dp[i - 1][2]) % 9901;
          dp[i][2] = (dp[i - 1][1] + dp[i - 1][0]) % 9901;
      }

      int result = (dp[row-1][0] + dp[row-1][1] + dp[row-1][2]) % 9901;
      System.out.println(result);
  }
}
  
```



## 개인문제 - 평범한배낭

```java

package com.company;

import java.io.*;
import java.util.StringTokenizer;

public class Main {
  public static void main(String[] args) throws IOException {
      BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
      StringTokenizer st = new StringTokenizer(br.readLine());

      //init
      int objCnt = Integer.parseInt(st.nextToken());
      int maxValue = Integer.parseInt(st.nextToken());

      int dp [][] = new int [objCnt + 1][maxValue+1];
      for(int i = 1; i < objCnt + 1; i++){
          StringTokenizer tmp = new StringTokenizer(br.readLine());
          int weight = Integer.parseInt(tmp.nextToken());
          int value = Integer.parseInt(tmp.nextToken());

          for(int j = 1; j < maxValue + 1; j++){
              dp[i][j] = dp[i-1][j];
              if(j - weight >= 0){
                  dp[i][j] = Math.max(dp[i-1][j], dp[i-1][j-weight] + value);
              }
          }
      }

      System.out.println(dp[objCnt][maxValue]);
  }
}  

```


## 개인문제 - 설탕배달

```java

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.util.Arrays;

public class Main {
    private static int dp[];

    public static int getMinCnt(int n){
        if(dp[n] != 5000) return dp[n];

        if(n < 3) {
            return 5000;
        } else{
            dp[n] = Math.min(getMinCnt(n - 3) + 1, dp[n]);
            if(n >= 5){
                dp[n] = Math.min(getMinCnt(n - 5) + 1, dp[n]);
            }
        }

        return dp[n];
    }

    public static void main(String[] args) throws IOException {
        // Init
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        int n = Integer.parseInt(br.readLine());

        dp = new int[n + 3];
        Arrays.fill(dp, 5000);
        dp[3] = 1;
        dp[5] = 1;

        int result = getMinCnt(n);
        System.out.println(dp[n] >= 5000 ? -1 : result);
    }
}

```