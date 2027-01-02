# Graphs

| Problem | Where I got stuck | Approach | Re-solved |
| --- | --- | --- | --- |
| [695 Max Area of Island](https://leetcode.com/problems/max-area-of-island/) | Marking visited cells and returning the area | Set `grid[i][j] = 0`, return `1 +` the DFS of the four neighbours, keep the maximum. | [ ] |
| [994 Rotting Oranges](https://leetcode.com/problems/rotting-oranges/) | Approach; when to add a minute | Multi-source BFS; add a minute per level while fresh oranges remain | [ ] |
| [133 Clone Graph](https://leetcode.com/problems/clone-graph/) | Why `visited[node] = copy` matters | Map original to clone to avoid duplicates in cycles; append cloned neighbours | [ ] |
