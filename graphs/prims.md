# Prims Algo

- find minimum spanning tree

<img width="855" height="523" alt="image" src="https://github.com/user-attachments/assets/5f651b63-076a-4baa-a754-2c57f1e07866" />

- visited array
- mst in a priority queue;
- min heap - [wt, node, parent] - stores edges traversed

<img width="839" height="467" alt="image" src="https://github.com/user-attachments/assets/36317c6a-bd77-455d-8016-a2fc60747b15" />
<img width="826" height="454" alt="image" src="https://github.com/user-attachments/assets/2c606656-9de4-4b01-91f3-ba359dd8fe5e" />

- edges are not added to min heap when they are visited, they are marked before it when we are at their predecessor

<img width="835" height="540" alt="image" src="https://github.com/user-attachments/assets/c6f2dbf1-5d12-4f2d-8b8d-d6e0d181443c" />

## Code

```cpp
int Prim(int V, vector<vector<int>> adj[]){
	priority_queue<
	pair<int,int>,
	vector<pair<int,int>>,
	greater<pair<int,int>> > pq;
	
	vector<int> visited(V,0);
	pq.push({0,0});
	
	while(!pq.empty()){
		auto it = pq.top();
		pq.pop();
		int node = it.second();
		int wt = it.first();
		
		if(vis[node]==1)
			continue;
		vis[node]=1;
		sum+=wt;
		for(auto it : adj[node]){
			int adjNode = it[0];
			int edW = it[1];
			if(!vis[adjNode]){
				pq.push({edW, adjNode});
			}
		}
	}
	return sum;
	
}
```
