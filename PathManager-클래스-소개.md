# PathManager
### ⚙이동
- Pathfinder로 부터 좀비의 이동 경로를 받아와 관리하고 이동을 진행함
### 📄Code

<details>
    <summary> 이동 </summary>
    <div markdown="1">

```c++
void PathManager::ProcessMovement()
{
	if (WhetherRecalculPath())
	{
		Pathfinder::GetPathfinder()->ClearPathCost(pathIndexArr);
                // 경로를 자주 계산하는 것을 방지하기 위한 쿨타임 시작
		zombie->StartPathfindingTimer();

		Vector3D targetLocation;
		if (zombie->GetTargetLocation(targetLocation))
		{
                        // 좀비의 경로 받아오기
			Pathfinder::GetPathfinder()->FindPath(zombie->GetLocation(), targetLocation, pathToTarget, pathIndexArr);
                        // 경로가 1 이하면 상태 전환
			if (pathToTarget.size() <= 1)
			{
				zombie->ClearPathfindingTimer();
				zombie->ChangeState();
				return;
			}
			else
			{
                                // 이동 상태 초기화
				InitializePathStatus();
			}
		}
		else
		{
                        // 타겟이 유효하지 않은 경우 상태 전환
			zombie->ChangeState();
		}
	}
        // 이동 진행
	FollowPath();
}

void PathManager::FollowPath()
{
	const float dist = nextPoint.GetDistance(zombie->GetLocation());
	if (dist <= GRID_DIST)
	{
		if (pathIdx > 0 && pathIdx < pathToTarget.size())
		{
                        // 현재 캐릭터가 위치한 그리드에서 이전 그리드(이미 지나온)를 통행 가능하게 변경 
			Pathfinder::GetPathfinder()->SetGridPassability(pathToTarget[pathIdx - 1], true);
		}
		if (pathIdx + 1 < pathToTarget.size())
		{
                        // 다음 그리드를 통행 불가능한 그리드로 설정
			Pathfinder::GetPathfinder()->SetGridPassability(pathToTarget[pathIdx + 1], false);

			pathIdx++;
			nextPoint = Vector3D(pathToTarget[pathIdx].x, pathToTarget[pathIdx].y, zombie->GetLocation().Z);
			nextDirection = (nextPoint - zombie->GetLocation()).Normalize();
			zombie->SetRotation(nextDirection.Rotation());
			zombie->SetNextGrid(nextPoint);
		}
	}
	zombie->AddMovement(nextDirection, nextPoint, walkSpeed);
}
```
<br>
    </div>
</details>

### ⚙재계산 필요 여부 판단
- 경로를 다시 계산해야 하는지 검사
### 📄Code

<details>
    <summary> 경로 재계산 검사 </summary>
    <div markdown="1">

```c++
bool PathManager::WhetherRecalculPath()
{
	if (zombie->GetAblePathfinding() == false)
		return false;

	if (pathToTarget.size() == 0 || pathIdx >= pathToTarget.size())
	{
		return true;
	}
	else
	{
		// 타겟 위치와 경로의 마지막 위치 간 거리가 70 이상이면 경로 다시 계산
		Vector3D targetLocation;
		if (zombie->GetTargetLocation(targetLocation))
		{
			const float destToTarget = targetLocation.GetDistance(Vector3D(pathToTarget.back().x, pathToTarget.back().y, targetLocation.Z));
			if (destToTarget > 70.f)
			{
				return true;
			}
		}
	}
	return false;
}
```
<br>
    </div>
</details>

---