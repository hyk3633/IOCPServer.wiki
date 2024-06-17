# Player (Character 클래스를 상속)
### ⚙인벤토리 연산
- 디아블로 식 인벤토리 구현
- 각 아이템이 가진 가로, 세로 크기를 인벤토리 내에 빈 공간에 맞춰보며 가능한 경우 추가
### 📄Code

<details>
    <summary> 인벤토리 연산 </summary>
    <div markdown="1">

```c++
// 아이템을 인벤토리 내에 추가하기 위해 루프를 돌며 맞는 공간이 있는지 검사하고 있으면 아이템 추가
bool Player::TryAddItem(shared_ptr<Item> item, const string& itemID)
{
	GridPoint gridSize = item->itemInfo.itemGridSize;
	for (int r = 0; r < rows; ++r)
	{
		for (int c = 0; c < columns; ++c)
		{
			if (IsPitInInventory(c + gridSize.x, r + gridSize.y) && IsRoomAvailable({ c, r }, gridSize))
			{
				AddItem({ c,r }, gridSize, itemID);
				return true;
			}
		}
	}

	gridSize = { gridSize.y, gridSize.x };
	for (int r = 0; r < rows; ++r)
	{
		for (int c = 0; c < columns; ++c)
		{
			if (IsPitInInventory(c + gridSize.y, r + gridSize.x) && IsRoomAvailable({ c, r }, gridSize))
			{
				item->Rotate();
				AddItem({ c, r}, gridSize, itemID);
				return true;
			}
		}
	}
	return false;
}

// 해당 크기가 인벤토리 크기 보다 작은지 검사
bool Player::IsPitInInventory(const int xSize, const int ySize)
{
	return (ySize > 0 && ySize <= rows && xSize > 0 && xSize <= columns);
}

// topLeftPoint에 아이템을 추가할 수 있는지 검사
bool Player::IsRoomAvailable(const GridPoint& topLeftPoint, const GridPoint& gridSize, const int itemIDNumber)
{
	for (int r = topLeftPoint.y; r < topLeftPoint.y + gridSize.y; ++r)
	{
		for (int c = topLeftPoint.x; c < topLeftPoint.x + gridSize.x; ++c)
		{
			if (itemIDNumber == -1 && inventoryGrids[r][c] != EMPTY)
				return false;
			else if (itemIDNumber != -1 && inventoryGrids[r][c] != EMPTY && inventoryGrids[r][c] != itemIDNumber)
				return false;
		}
	}
	return true;
}

// 아이템을 인벤토리 격자에서 topLeftPoint 위치에 추가
void Player::AddItem(const GridPoint& topLeftPoint, const GridPoint& gridSize, const string& itemID)
{
	possessedItems[itemID] = topLeftPoint;
	AddItemToIDNumberMap(itemID);
	const int itemIDNumber = itemIDNumberMap[itemID];
	for (int r = topLeftPoint.y; r < topLeftPoint.y + gridSize.y; ++r)
	{
		for (int c = topLeftPoint.x; c < topLeftPoint.x + gridSize.x; ++c)
		{
			inventoryGrids[r][c] = itemIDNumber;
		}
	}
	PrintInventoryStatus();
}



```
<br>
    </div>
</details>

---

### ⚙좀비 상호작용 상태 갱신
- wait 함수를 통해 좀비와의 레슬링이 연속하여 발생하지 않도록 함
### 📄Code

<details>
    <summary> 좀비 상호작용 관련 코드 </summary>
    <div markdown="1">

```c++
// 해당 플레이어의 패킷 수신 주기에 맞춰 호출되어 시간 연산
void Player::Waiting()
{
	if (wrestleState == EWrestleState::WAITING)
	{
		wrestleWaitElapsedTime += 0.016f;
		if (wrestleWaitElapsedTime >= wrestleWaitTime)
		{
			wrestleWaitElapsedTime = 0.f;
			wrestleState = EWrestleState::ABLE;
		}
	}
}

void Player::RegisterWrestlingCallback(WrestlingCallback wc)
{
	wrestlingCb = wc;
}

void Player::WrestleStateOn()
{
	wrestleState = EWrestleState::WRESTLING;
        // 레슬링 시작 시 호출하는 콜백
	wrestlingCb(GetNumber());
}

void Player::WrestleStateOff()
{
	wrestleState = EWrestleState::WAITING;
}
```
<br>
    </div>
</details>