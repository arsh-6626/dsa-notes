!image.png

## BFS on Adjacency List

- uses queue
- O(v+e) complexity

```cpp
void bfs(vector<vector<int>> &adj, int start){
	int v = adj.size();
	vector<bool> visited(v, false);
	queue<int> q;
	visited[start] = true;
	q.push(start);
	while(!q.empty()){
		int node = q.front();
		q.pop();
		cout << node <<endl;
		for(int neighbour : adj[node]){
			if(!visited[neighbour]){
				visited[neighbour]=true;
				q.push(neighbour);
			}
		}
	}
}
```

## BFS of Adjacency Matrix

```cpp
void bfs(int si, int sj, vector<vector<int>> &grid){
	int n = grid.size();
	int m = grid[0].size();
	
	queue<pair<int,int>> q;
	q.push({si, sj});
	grid[si][sj]=0;
	int dx[4] = {1,-1,0,0};
	int  dy[4] = {0,0,1,-1};
	
	while(!q.empty()){
		auto [x,y] = q.front();
		q.pop();
		for(int d=;d<4;d++){
			int nx = x+dx[d];
			int ny = x+dy[d];
			if(nx>=0 && ny>=0 && nx<n && ny<m && grid[nx][ny]==1){
				grid[nx][ny]=0;
				q.push({nx,ny});
			}
		}
	}
}
```
