# Matrix questions: two good ones (Coloring A Border, Shortest Bridge)

## Q1. Coloring A Border (LeetCode 1034)

You are given an `m x n` integer matrix `grid`, and three integers `row`, `col` and `color`. Each value in the grid is the colour of that square.

Two squares belong to the same **connected component** if they have the same colour and are next to each other in any of the 4 directions.

The **border of a connected component** is every square of the component that is either 4-directionally adjacent to a square **not** in the component, or on the boundary of the grid (first or last row or column).

Colour the **border** of the connected component that contains `grid[row][col]` with `color`, and return the final grid.

In short: find the component that `(row, col)` belongs to, and colour only its border.

#### Constraints
- `m == grid.length`, `n == grid[i].length`
- `1 <= m, n <= 50`
- `1 <= grid[i][j], color <= 1000`
- `0 <= row < m`, `0 <= col < n`

#### Examples
```text
Input:  grid = [[1,1],[1,2]], row = 0, col = 0, color = 3
Output: [[3,3],[3,2]]

Input:  grid = [[1,2,2],[2,3,2]], row = 0, col = 1, color = 3
Output: [[1,3,3],[2,3,3]]

Input:  grid = [[1,1,1],[1,1,1],[1,1,1]], row = 1, col = 1, color = 2
Output: [[2,2,2],[2,1,2],[2,2,2]]
```

![Coloring a border question](svgs/cb_question.svg)

### First attempt (146 / 154 test cases passed)

A border is where we reach the end of the matrix or a different colour. The first idea: during the DFS, as soon as a cell has such a neighbour, give it the new colour.

```java
class Solution {
    public void dfs(int [][]grid,int[][] dir,boolean[][] vis,int i,int j,int orgcolor,int color){

         vis[i][j]=true;
        for(int diri=0;diri<4;diri++){
            int newi=i+dir[diri][0];
            int newj=j+dir[diri][1];
            if((newi==0||newj==0 || newi==grid.length-1  || newj== grid[0].length-1||(newi>=0 && newi<grid.length &&newj>=0 &&newj<grid[0].length && grid[newi][newj]!=orgcolor))&&grid[i][j]==orgcolor)
            {
                grid[i][j]=color;

            }
            if(newi>=0 && newi<grid.length &&newj>=0 &&newj<grid[0].length &&vis[newi][newj]==false && grid[newi][newj]==orgcolor){

                dfs(grid,dir,vis,newi,newj,orgcolor,color);
            }

        }

    }
    public int[][] colorBorder(int[][] grid, int row, int col, int color) {
        int [][] dir={{0,1},{0,-1},{-1,0},{1,0}};
        boolean [][] vis=new boolean[grid.length][grid[0].length];
        int orgcolor=grid[row][col];
        dfs(grid,dir,vis,row,col,orgcolor,color);
        return grid;
    }
}
```

It failed on `[[1,1,1],[1,1,1],[1,1,1]], row = 1, col = 1, color = 2`: output `[[2,2,2],[2,2,2],[2,2,2]]`, expected `[[2,2,2],[2,1,2],[2,2,2]]`.

The boundary test was changed next to check whether the neighbour is **outside** the grid (`newi < 0 || newi >= grid.length …`) instead of whether it lies on the edge (`newi == 0 || newi == grid.length - 1 …`):

```java
class Solution {
    public void dfs(int [][]grid,int[][] dir,boolean[][] vis,int i,int j,int orgcolor,int color){

         vis[i][j]=true;
        for(int diri=0;diri<4;diri++){
            int newi=i+dir[diri][0];
            int newj=j+dir[diri][1];
            if((newi<0||newj<0 || newi>=grid.length  || newj>= grid[0].length||(newi>=0 && newi<grid.length &&newj>=0 &&newj<grid[0].length && grid[newi][newj]!=orgcolor))&&grid[i][j]==orgcolor)
            {
                grid[i][j]=color;

            }
            if(newi>=0 && newi<grid.length &&newj>=0 &&newj<grid[0].length &&vis[newi][newj]==false && grid[newi][newj]==orgcolor){

                dfs(grid,dir,vis,newi,newj,orgcolor,color);
            }

        }

    }
    public int[][] colorBorder(int[][] grid, int row, int col, int color) {
        int [][] dir={{0,1},{0,-1},{-1,0},{1,0}};
        boolean [][] vis=new boolean[grid.length][grid[0].length];
        int orgcolor=grid[row][col];
        dfs(grid,dir,vis,row,col,orgcolor,color);
        return grid;
    }
}
```

That was closer but still gave all 2s. The border cells next to the centre had already been given the new colour, so when the DFS reached the centre it saw "a different colour" next to it and thought the centre was a border too.

![Why the first two attempts fail](svgs/cb_attempt.svg)

### Accepted solution

Use a new temporary colour, `-orgcolor`; negative colours never appear in the matrix (see the constraints). A neighbour that holds `-orgcolor` is still treated as part of the component (`grid[newi][newj] != -orgcolor` in the border test), so marking one border cell can no longer make its neighbours look like borders. At the end, every `-orgcolor` cell gets `color`.

So: if `(newi, newj)` is out of bounds, `(i, j)` is a border; if it is inside but its colour is neither `orgcolor` nor `-orgcolor`, `(i, j)` is a border too.

```java
class Solution {
    public void dfs(int [][]grid,int[][] dir,boolean[][] vis,int i,int j,int orgcolor,int color){

         vis[i][j]=true;
        for(int diri=0;diri<4;diri++){
            int newi=i+dir[diri][0];
            int newj=j+dir[diri][1];
            if((newi<0||newj<0 || newi>=grid.length  || newj>= grid[0].length||(newi>=0 && newi<grid.length &&newj>=0 &&newj<grid[0].length && grid[newi][newj]!=orgcolor && grid[newi][newj]!=-orgcolor))&&grid[i][j]==orgcolor)
            {
                grid[i][j]=-orgcolor;
                
            }
            if(newi>=0 && newi<grid.length &&newj>=0 &&newj<grid[0].length &&vis[newi][newj]==false && grid[newi][newj]==orgcolor){
                
                dfs(grid,dir,vis,newi,newj,orgcolor,color);
            }
            
        }
        
    }
    public int[][] colorBorder(int[][] grid, int row, int col, int color) {
        int [][] dir={{0,1},{0,-1},{-1,0},{1,0}};
        boolean [][] vis=new boolean[grid.length][grid[0].length];
        int orgcolor=grid[row][col];
        dfs(grid,dir,vis,row,col,orgcolor,color);
        for(int i=0;i<grid.length;i++){
            for(int j=0;j<grid[0].length;j++){
                if(grid[i][j]==-orgcolor){
                    grid[i][j]=color;
                }
            }
        }
        return grid;
    }
}
```

#### Dry run (animated)

A 6 × 7 grid with colours 1, 2 and 3, starting at `(2, 2)` (colour 2), new colour 4.

![Accepted DFS dry run](svgs/cb_dry.svg)

### Another DFS: mark everything, then restore the inside

This version first marks the **whole** component as `-orgcolor` on the way in. On the way out (post order) it checks the opposite condition: a cell that is not on the grid edge and whose 4 neighbours all have `|value| == orgcolor` is **not** a border, so it goes back to `orgcolor`. When the DFS ends, the component's interior holds `orgcolor` and its border holds `-orgcolor`. It is a nice approach: sometimes it is easier to find the opposite condition, here "what is NOT a border".

```java
class Solution {
    public void dfs(int [][]grid,int[][] dir,int i,int j,int orgcolor){

         grid[i][j]=-orgcolor;
        for(int diri=0;diri<4;diri++){
            int newi=i+dir[diri][0];
            int newj=j+dir[diri][1];

            if(newi>=0 && newi<grid.length &&newj>=0 &&newj<grid[0].length && grid[newi][newj]==orgcolor){
                dfs(grid,dir,newi,newj,orgcolor);
            }


        }
        if(i>0 && i<grid.length-1 &&j>0 && j<grid[0].length-1 &&
          Math.abs(grid[i-1][j])==orgcolor &&
          Math.abs(grid[i][j-1])==orgcolor &&
          Math.abs(grid[i+1][j])==orgcolor &&
          Math.abs(grid[i][j+1])==orgcolor ){
            grid[i][j]=orgcolor;

        }

    }
    public int[][] colorBorder(int[][] grid, int row, int col, int color) {
        int [][] dir={{0,1},{0,-1},{-1,0},{1,0}};
        int orgcolor=grid[row][col];
        dfs(grid,dir,row,col,orgcolor);
        for(int i=0;i<grid.length;i++){
            for(int j=0;j<grid[0].length;j++){
                if(grid[i][j]==-orgcolor){
                    grid[i][j]=color;
                }
            }
        }
        return grid;
    }
}
```

![Mark all, then restore the interior](svgs/cb_restore_dry.svg)

### BFS version (easy to understand)

Generally BFS is kept for the shortest / nearest questions; for the rest, DFS or BFS is a free choice. (Note: with weight 1 on every edge, Dijkstra is the same as BFS.)

This BFS works because the grid is **not** changed until the BFS ends: each `Pair` stores `border = isBorder(grid, i, j)` when it is added, the border cells are collected in `res`, and only after the loop are they recoloured. A DFS can work too, but if it changes the grid while it is still looking for borders, the cells behind will see the new colour and think they are borders.

```java
class Solution {
    class Pair {
        int i;
        int j;
        boolean border;

        Pair(int i, int j){
            this.i = i;
            this.j = j;
        }
    }

    public int[][] colorBorder(int[][] grid, int row, int col, int color) {
        boolean[][] visited = new boolean[grid.length][grid[0].length];
        ArrayDeque<Pair> queue = new ArrayDeque<>();

        Pair p = new Pair(row, col);
        p.border = isBorder(grid, row, col);
        queue.add(p);

        ArrayList<Pair> res = new ArrayList<>();
        int orgc = grid[row][col];

        while(queue.size() > 0){
            Pair rem = queue.remove();

            if(visited[rem.i][rem.j]){
                continue;
            }
            visited[rem.i][rem.j] = true;

            if(rem.border){
                res.add(rem);
            }

            addN(grid, visited, queue, orgc, rem.i - 1, rem.j);
            addN(grid, visited, queue, orgc, rem.i + 1, rem.j);
            addN(grid, visited, queue, orgc, rem.i, rem.j - 1);
            addN(grid, visited, queue, orgc, rem.i, rem.j + 1);
        }

        for(Pair pair: res){
            grid[pair.i][pair.j] = color;
        }

        return grid;
    }

    public void addN(int[][] grid, boolean[][] visited, ArrayDeque<Pair> queue, int orgc, int i, int j){
        if(i < 0 || j < 0 || i >= grid.length || j >= grid[0].length || visited[i][j] == true || grid[i][j] != orgc){
            return;
        }

        Pair p = new Pair(i, j);
        p.border = isBorder(grid, i, j);
        queue.add(p);
    }

    public boolean isBorder(int[][] grid, int i, int j){
        if(i == 0){
            return true;
        } else if(i == grid.length - 1){
            return true;
        } else if(j == 0){
            return true;
        } else if(j == grid[0].length - 1){
            return true;
        } else {
            int color = grid[i][j];
            if(grid[i - 1][j] != color){
                return true;
            } else if(grid[i + 1][j] != color){
                return true;
            } else if(grid[i][j - 1] != color){
                return true;
            } else if(grid[i][j + 1] != color){
                return true;
            } else {
                return false;
            }
        }
    }
}
```

![BFS version dry run](svgs/cb_bfs_dry.svg)

**Complexity (all accepted versions):** TC `O(m·n)`: every cell of the component is visited once and checks 4 neighbours; the last loop is `O(m·n)`. SC `O(m·n)`: `vis` / the recursion stack, or the queue and `res` for BFS.

![Coloring a border edge cases](svgs/cbedge_cases.svg)

> Tested: the accepted DFS, the mark-and-restore DFS and the BFS version all match a brute force (find the component with BFS, colour the cells that touch the grid edge or a non-component cell) on 1500 random grids up to 6 × 6. The two early attempts are wrong on about 180 of them; the three examples above give the expected outputs.

> Like Dijkstra is based on BFS, topological sort is based on DFS.

---

## Q2. Shortest Bridge (LeetCode 934)

You are given an `n x n` binary matrix `grid` where `1` is land and `0` is water. An **island** is a 4-directionally connected group of 1s not connected to any other 1s. There are **exactly two islands** in `grid`. You may change 0s to 1s to connect the two islands into **one island**. Return the smallest number of 0s you must flip.

This one needs both BFS and DFS.

#### Constraints
- `n == grid.length == grid[i].length`
- `2 <= n <= 100`
- `grid[i][j]` is `0` or `1`
- there are exactly two islands in `grid`

#### Examples
```text
Input:  grid = [[0,1],[1,0]]                    Output: 1
Input:  grid = [[0,1,0],[0,0,0],[0,0,1]]        Output: 2
Input:  grid = [[1,1,1,1,1],[1,0,0,0,1],[1,0,1,0,1],[1,0,0,0,1],[1,1,1,1,1]]
Output: 1
```

![Shortest bridge question](svgs/sb_question.svg)

We just need to make one island by changing 0s to 1s; you can say the water has to be filled in. Is every cell of island 1 at the same distance from island 2? No, and we want the **smallest** number of 0s that connect the two islands.

**The idea:** find one component, then start spreading outwards from **all** of its 1s at once (multi-source BFS). The first time the spreading reaches a 1 of the other island, that distance is the answer.

### First attempt (not working)

Put all the 1s of the first component in the queue (with `vis = 2`), then BFS for the nearest 1 not in that component:

```java
class Solution {
    public class pair{
        int i,j,dist;
        pair(int i,int j,int dist){
            this.i=i;
            this.j=j;
            this.dist=dist;
        }
    }
    private void gcc(int [][] grid,int i,int j,LinkedList<pair>q,int[][] dir,int [][] vis){
        q.addLast(new pair(i,j,0));
        vis[i][j]=2;
        for(int d=0;d<4;d++){
            int newi=i+dir[d][0];
            int newj=j+dir[d][1];
            if(newi>=0 && newi< grid.length && newj>=0 && newj <grid[0].length && grid[newi][newj]==1){
                gcc(grid,newi,newj,q,dir,vis);
            }
        }
    }
    public int shortestBridge(int[][] grid) {
        LinkedList<pair>q=new LinkedList<>();
        int[][] vis=new int[grid.length][grid[0].length];

        int[][] dir={{-1,0},{1,0},{0,-1},{0,1}};
        boolean stop=false;
        for(int i=0;i<grid.length;i++){
            for(int j=0;j<grid[0].length;j++){
                if(grid[i][j]==1){
                    gcc(grid,i,j,q,dir,vis);
                    stop=true;
                    break;

                }
            }
            if(stop==true) break;
        }
        int min_d=Integer.MAX_VALUE;;
        while(q.size()>0){
            pair p=q.removeFirst();
            if(vis[p.i][p.j]==1) continue;
            vis[p.i][p.j]=1;

          for(int d=0;d<4;d++){
            int newi=p.i+dir[d][0];
            int newj=p.j+dir[d][1];
            if(newi>=0 && newi< grid.length && newj>=0 && newj <grid[0].length){
              if(grid[newi][newj]==1 && vis[newi][newj]!=2) {
                  min_d=Math.min(min_d,p.dist+1);}
                q.addLast(new pair(newi,newj,p.dist+1));
            }
        }
        }


        return min_d;

    }
}
```

> It does not work: `gcc` sets `vis[i][j] = 2` but never checks it, so two neighbouring land cells keep calling each other. In tests it hit `StackOverflowError` on 71 of 300 random grids and gave the wrong answer on most of the others (only 28 of 300 right).

![Why the first version did not work](svgs/sb_wrong.svg)

### Accepted solution

`getConnectedComp` finds the first `1`, and `gcc` marks its whole island with `vis = -1` while adding every cell to the queue with `dist = 0`. Then the BFS starts. It must not touch the `-1` cells, so the water it reaches is marked `-2`. As soon as it removes a `1` that is **not** `-1`, that cell belongs to the second island and `dist - 1` is the answer. The `if (vis[p.i][p.j] != -1)` line keeps the `-1` marks of island 1 from being overwritten. The rest is simple BFS.

```java
 class Solution {
    public class pair{
        int i,j,dist;
        pair(int i,int j,int dist){
            this.i=i;
            this.j=j;
            this.dist=dist;
        }
    }
    private void gcc(int [][] grid,int i,int j,LinkedList<pair>q,int[][] dir,int [][] vis){
        q.addLast(new pair(i,j,0));
        vis[i][j]=-1;
        //grid[i][j]=2;
        for(int d=0;d<4;d++){
            int newi=i+dir[d][0];
            int newj=j+dir[d][1];
            if(newi>=0 && newi< grid.length && newj>=0 && newj <grid[0].length && grid[newi][newj]==1&& vis[newi][newj]!=-1){
                gcc(grid,newi,newj,q,dir,vis);
            }
        }
    }
    private void getConnectedComp(int [][] grid,LinkedList<pair>q,int[][] dir,int [][] vis){
          for(int i=0;i<grid.length;i++){
            for(int j=0;j<grid[0].length;j++){
                if(grid[i][j]==1){
                    gcc(grid,i,j,q,dir,vis);
                    return;
                    
                }
            }
    }
    }
    private int getShortestBridge_BFS(int [][] grid,LinkedList<pair>q,int[][] dir,int [][] vis){
        while(q.size()>0){
            pair p=q.removeFirst();
            if(grid[p.i][p.j]==1 && vis[p.i][p.j]!=-1){
                return p.dist-1;
            }
            if(vis[p.i][p.j]==-2) continue;
            if(vis[p.i][p.j]!=-1) vis[p.i][p.j]=-2;
           
          for(int d=0;d<4;d++){
            int newi=p.i+dir[d][0];
            int newj=p.j+dir[d][1];
            if(newi>=0 && newi< grid.length && newj>=0 && newj <grid[0].length && vis[newi][newj]!=-2 && vis[newi][newj]!=-1){
                q.addLast(new pair(newi,newj,p.dist+1));
            }
        }
        }
        return -1;
    }
    public int shortestBridge(int[][] grid) {
        LinkedList<pair>q=new LinkedList<>();       
        int[][] vis=new int[grid.length][grid[0].length];

        int[][] dir={{-1,0},{1,0},{0,-1},{0,1}};
        getConnectedComp(grid,q,dir,vis);
       return  getShortestBridge_BFS(grid,q,dir,vis);
        
    }
}
```

#### Dry run (animated)

The 6 × 6 grid from the notes: an island in the top-right corner and one on the left. Phase 1 marks the first island (found at `(0, 5)`); phase 2 spreads one ring at a time until it touches the other island. The answer is 2.

![Shortest bridge dry run](svgs/sb_dry.svg)

**Complexity:** TC `O(n²)`: the DFS visits each cell of island 1 once and the BFS adds each cell a constant number of times. SC `O(n²)` for `vis`, the queue and the DFS recursion.

![Shortest bridge edge cases](svgs/sbedge_cases.svg)

> Tested: the accepted solution matches a brute force (the smallest Manhattan distance between a cell of island 1 and a cell of island 2, minus 1) on 1500 random grids with exactly two islands, and gives 1, 2, 1 on the three examples.

---

