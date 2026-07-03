# Floyd Warshal ALgorithm

shortest path from all node to every node
- multisource shortest path algorithm
- also does negative cycle detection

<img width="709" height="759" alt="image" src="https://github.com/user-attachments/assets/cc961dfd-d750-47a9-a70c-65fed098b27a" />

<img width="715" height="309" alt="image" src="https://github.com/user-attachments/assets/8b2c233f-1b3e-4ebe-8f3a-1c9e22dc48ba" />

<img width="707" height="757" alt="image" src="https://github.com/user-attachments/assets/db65514a-0fac-4d34-8a4b-9082a22fa0d3" />


## Negative Cycle Detection

<img width="788" height="534" alt="image" src="https://github.com/user-attachments/assets/44a66c3a-df12-4711-b82b-3a8008bbd83d" />

## Code

```cpp
void floyd_warshal(vector<vector<int>> &matrix){
	int n = matrix.size();
	for(int i=0;i<N;i++){
		for(int j=0;j<n;j++){
			if(matrix[i][j]==-1)//not reachable
				matrix[i][j] = 1e9;
			if(i==j) matrix[i][i]=0;
		}
	}	
	for(int k=0;k<n;k++){\\via loop
		for(int i=0;i<n;i++){
			for(int j=0;j<n;j++){
				matrix[i][j] = min(matrix[i][j], matrik[i][k]+matrix[k][j];
			}
		}
	}
}
```
