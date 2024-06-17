# ItemManager
### ⚙아이템 생성
### 📄Code

<details>
    <summary> 아이템 생성 </summary>
    <div markdown="1">

```c++
ItemManager::ItemManager(ItemDestroyCallback idc)
{
	itemDestroyCb = idc;

	jsonComponent = make_unique<JsonComponent>();
	jsonComponent->Initialize();

	stringstream concreteInfoStream;
	ItemInfo itemInfo;
        // 아이템 위치 정보
	vector<pair<Vector3D, int>> itemPlacedInfos;

	jsonComponent->GetPlacedItemInfo(itemPlacedInfos);
	for (int i = 0; i < itemPlacedInfos.size(); i++)
	{
                // 아이템 고유 ID 생성
		const string itemID = MakeItemUUID();
		jsonComponent->GetItemCommonInfo(itemPlacedInfos[i].second, itemInfo);
		jsonComponent->GetItemConcreteInfo(itemPlacedInfos[i].second, itemInfo.itemType, concreteInfoStream);
		itemMap[itemID] = make_shared<Item>(EItemState::Activated, itemInfo, concreteInfoStream, itemPlacedInfos[i].first);

		activatedItemMap[itemID] = itemMap[itemID];

		concreteInfoStream.str() = "";
	}
        // 아이템 유형별 기능 함수 포인터 맵
	itemFunction[EItemMainType::RecoveryItem] = &ItemManager::Healing;
}
```
<br>
    </div>
</details>

---

### ⚙아이템 활성화 및 비활성화
- 플레이어가 획득한 아이템은 비활성화 처리하여 다른 플레이어가 획득할 수 없게함
- 모든 아이템 구조체를 저장하는 맵에서 획득 여부에 따라 활성화 아이템 맵 또는 비활성화 아이템 맵으로 포인터 복사
### 📄Code

<details>
    <summary> 활성화 및 비활성화 </summary>
    <div markdown="1">

```c++
void ItemManager::SetItemStateToActivated(const string& itemID)
{
	lock_guard<mutex> lock(itemMutex);
	itemMap[itemID]->state = EItemState::Activated;
	if (deactivatedItemMap.find(itemID) != deactivatedItemMap.end())
	{
		deactivatedItemMap.erase(itemID);
	}
	activatedItemMap[itemID] = itemMap[itemID];
}

void ItemManager::SetItemStateToDeactivated(const string& itemID)
{
	lock_guard<mutex> lock(itemMutex);
	itemMap[itemID]->state = EItemState::Deactivated;
	if (activatedItemMap.find(itemID) != activatedItemMap.end())
	{
		activatedItemMap.erase(itemID);
	}
	deactivatedItemMap[itemID] = itemMap[itemID];
}
```
<br>
    </div>
</details>

---

### ⚙아이템 사용 처리
- 아이템의 유형에 따라 콜백 함수를 호출하여 효과 반영
### 📄Code

<details>
    <summary> 아이템 사용 </summary>
    <div markdown="1">

```c++
void ItemManager::UseItem(shared_ptr<Player> player, const string& itemID, const int consumedAmount)
{
	if (itemMap.find(itemID) != itemMap.end())
	{
		shared_ptr<Item> item = itemMap[itemID];
		if (itemFunction.find(item->itemInfo.itemType) != itemFunction.end())
		{
			(this->*itemFunction[item->itemInfo.itemType])(player, itemID);
		}

		int itemQuantity = item->itemInfo.quantity;
		item->itemInfo.quantity = max(itemQuantity - consumedAmount, 0);
		if (item->itemInfo.quantity == 0)
		{
			DestroyItem(player->GetNumber(), itemID);
		}
	}
	else
	{
		cout << "[ERROR] : 존재하지 않는 아이템 ID\n";
	}
}

// 아이템 유형 Enum 값을 통해 맵에 저장된 콜백 함수를 호출함, Recovery 타입의 아이템은 Healing 함수 호출
void ItemManager::Healing(std::shared_ptr<Player> player, const string& itemID)
{
	RecoveryItemInfo recoveryItemInfo;
	ParseInfo(itemMap[itemID]->concreteInfoStream, recoveryItemInfo);
	player->Heal(recoveryItemInfo.recoveryAmount);
	cout << "[Log] : 플레이어 " << player->GetPlayerID() << " 가 체력 " << recoveryItemInfo.recoveryAmount << " 회복\n";
}
```
<br>
    </div>
</details>

---
