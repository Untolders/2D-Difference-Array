You are given a 2D integer matrix mat[][] of size n × m and a list of q operations opr[][]. Each operation is represented as an array [v, r1, c1, r2, c2], where:

v is the value to be added
(r1, c1) is the top-left cell of a submatrix
(r2, c2) is the bottom-right cell of the submatrix (inclusive)
For each of the q operations, add v to every element in the submatrix from (r1, c1) to (r2, c2). Return the final matrix after applying all operations.

Examples:
```
Input: mat[][] = [[1, 2, 3],  opr[][] = [[2, 0, 0, 1, 1], [-1, 1, 0, 2, 2]]
                [1, 1, 0],
                [4,-2, 2]]
Output: [[3, 4, 3],
        [2, 2, -1],
        [3, -3, 1]]
 ```
Explanation: ![blobid1_1753512754](https://github.com/user-attachments/assets/3c17e70f-5957-4067-b2ff-83c696b2355d)


Constraint:
1 ≤ n×m, q ≤ 105
0 ≤ r1 ≤ r2 ≤ n - 1
0 ≤ c1 ≤ c2 ≤ m - 1
-104 ≤ mat[i][j], v ≤ 104

```cpp

class Solution {
  public:
    vector<vector<int>> applyDiff2D(vector<vector<int>>& mat,
                                    vector<vector<int>>& opr) {
        int n = mat.size(), m = mat[0].size();
        vector<vector<int>> diff(n, vector<int>(m, 0));
        for (auto& it : opr){
            int v = it[0], r1 = it[1], c1 = it[2], r2 = it[3], c2 = it[4];
            for (int i = r1; i <= r2; i++){
                diff[i][c1] += v;
                if (c2+1<m) diff[i][c2+1] -= v;
            }
        }
        for (int i = 0; i < n; i++){
            for (int j = 1; j < m; j++){
                diff[i][j] = diff[i][j-1] + diff[i][j];
            }
        }
        for (int i = 0; i < n; i++){
            for (int j = 0; j < m; j++){
                mat[i][j] += diff[i][j];
            }
        }
        return mat;
   
        
    }
};
```
