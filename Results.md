# Results
__deltaImgJS version 0.2__  
These results were tested with Firefox 53.0 (32-bit) on ubuntu 14.04.  
This test was based on [`canvasFrm.html`](https://gist.github.com/YujiSODE/2e45dc244220bb93d6b69ea247dbdc56).

## Parameters
`var y=deltaImgJS('sample1','sample2');`  
`y(10,1000,0.05);`  
`y.result;`

## Table 1. comparison: Graph.
_p_-values  

| \\ | `graph_A1.png` | `graph_A2.png` | `graph_B1.png` | `graph_B2.png` | `graph_C1.png` | `graph_C2.png` | / |
| --- | :--- | :--- | :--- | :--- | :--- | :--- | ---|
| `graph_A1.png` | 1     | -     | -     | -    | - | - | `graph_A1.png` |
| `graph_A2.png` | 1     | 1     | -     | -    | - | - | `graph_A2.png` |
| `graph_B1.png` | 0.79  | 0.771 | 1     | -    | - | - | `graph_B1.png` |
| `graph_B2.png` | 0.755 | 0.779 | 1     | 1    | - | - | `graph_B2.png` |
| `graph_C1.png` | 0.893 | 0.905 | 0.742 | 0.75 | 1 | - | `graph_C1.png` |
| `graph_C2.png` | 0.87  | 0.902 | 0.734 | 0.766| 1 | 1 | `graph_C2.png` |

![graph_a1](https://cloud.githubusercontent.com/assets/19919184/25563612/428ce820-2dda-11e7-98a1-12e6ebdc693e.png)  
__Figure 1. graph_A1.png.__  
![graph_a2](https://cloud.githubusercontent.com/assets/19919184/25563631/024e7444-2ddb-11e7-8dcb-b2b1ad3f3bda.png)  
__Figure 2. graph_A2.png.__  
![graph_b1](https://cloud.githubusercontent.com/assets/19919184/25563659/7b318784-2ddb-11e7-9eef-398f5756ceea.png)  
__Figure 3. graph_B1.png.__  
![graph_b2](https://cloud.githubusercontent.com/assets/19919184/25563662/8ccfb95c-2ddb-11e7-89c0-e43465aeab8e.png)  
__Figure 4. graph_B2.png.__  
![graph_c1](https://cloud.githubusercontent.com/assets/19919184/25563685/374dbe1a-2ddc-11e7-9253-7fbdb35853ff.png)  
__Figure 5. graph_C1.png.__  
![graph_c2](https://cloud.githubusercontent.com/assets/19919184/25563690/5336edae-2ddc-11e7-9e66-a736ae40f6ff.png)  
__Figure 6. graph_C2.png.__