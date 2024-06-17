# Pathfinder 
### ⚙경로 계산
- 현재 위치와 목적지 위치를 받아 경로를 반환
### 📄Code

<details>
    <summary> 경로 계산 </summary>
    <div markdown="1">

```c++
void Pathfinder::FindPath(const Vector3D& start, const Vector3D& dest, vector<Pos>& path, vector<Pos>& pathIndexArr)
{
	path.clear();
	pathIndexArr.clear();

	Pos destPos = { VectorToCoordinatesY(dest.Y), VectorToCoordinatesX(dest.X) };
	if (CanGo(destPos) == false)
	{
		return;
	}
	const int sy = VectorToCoordinatesY(start.Y);
	const int sx = VectorToCoordinatesX(start.X);

	// 목적지가 현재 위치 보다 높은 곳 인지? (높은 곳이면 true)
	const bool isGoingUp = grids[destPos.y][destPos.x].height - grids[sy][sx].height > 0 ? true : false;

	Pos startPos = Pos(sy, sx);
	vector<vector<bool>> visited(lengthSize, vector<bool>(widthSize, false));
	vector<vector<int>> best(lengthSize, vector<int>(widthSize, INT_MAX));
	map<Pos, Pos> parent;
	priority_queue<aStarNode> pq;

	{
		int g = 0;
		int h = (abs(destPos.y - sy) + abs(destPos.x - sx)) * 10;
		pq.push({ -(g + h), g, startPos });
		best[sy][sx] = g + h;
		parent[startPos] = startPos;
	}

	bool findDest = false;
	Pos lastVistedPos;
	float minDest = 10000.f;
	while (!pq.empty())
	{
		aStarNode node = pq.top();
		pq.pop();

		if (visited[node.pos.y][node.pos.x] || best[node.pos.y][node.pos.x] < -node.f)
			continue;

		visited[node.pos.y][node.pos.x] = true;

		if (node.pos == destPos)
		{
			findDest = true;
			break;
		}

		for (int dir = 0; dir < 8; ++dir)
		{
			Pos nextPos = node.pos + front[dir];

			if (CanGo(nextPos) == false || visited[nextPos.y][nextPos.x])
				continue;

			const int heightCost = floor(grids[node.pos.y][node.pos.x].height - grids[nextPos.y][nextPos.x].height + 0.5f) * (isGoingUp ? costWeight : -costWeight);
			const int g = node.g + cost[dir] + grids[nextPos.y][nextPos.x].extraCost + grids[nextPos.y][nextPos.x].pathCost + heightCost;
			const int h = (abs(destPos.y - nextPos.y) + abs(destPos.x - nextPos.x)) * 10;
			if (best[nextPos.y][nextPos.x] <= g + h)
				continue;

			best[nextPos.y][nextPos.x] = g + h;
			pq.push({ -(g + h),g,nextPos });
			parent[nextPos] = node.pos;

			// 목적지에 도달 불가능한 경우를 대비해 목적지에 가장 가까운 그리드를 저장해둠
			if (destPos.GetDistance(nextPos) < minDest)
			{
				minDest = destPos.GetDistance(nextPos);
				lastVistedPos = nextPos;
			}
		}
	}

	Pos nextPos = findDest ? destPos : lastVistedPos;
	while (nextPos != parent[nextPos])
	{
		path.push_back(grids[nextPos.y][nextPos.x].pos);
		pathIndexArr.push_back({nextPos.y, nextPos.x});
		grids[nextPos.y][nextPos.x].pathCost += HW;
		nextPos = parent[nextPos];
	}

	reverse(path.begin(), path.end());
}
```
<br>
    </div>
</details>

---