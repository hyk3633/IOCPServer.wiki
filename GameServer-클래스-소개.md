# GameServer (IOCPServer 클래스를 상속)
### ⚙좀비 관련 동작을 처리하는 워커 스레드 생성
### 📄Code

<details>
    <summary> 좀비 워커 스레드 </summary>
    <div markdown="1">

```c++
void GameServer::ZombieThread()
{
	InitializeZombieInfo();
	
	bool packetFlag = true, sendFlag = false;
	int zombieCount = 0;

	while (1)
	{
		if (zombieThreadElapsedTime >= zombiePacketSendingInterval)
		{
			packetFlag = true;
		}
		if (playerMap.size())
		{
			if (zombieMap.size() == 0)
				break;

			EnterCriticalSection(&critsecZombieInfo);
			for (auto& kv : zombieMap)
			{
				kv.second->Update();
				if (kv.second->GetSendInfoBit())
				{
					zombieCount++;
					sendFlag = true;
				}
			}

			if (packetFlag && sendFlag)
			{
				stringstream sendStream;
				sendStream << static_cast<int>(EPacketType::SYNCH_ZOMBIE) << "\n";
				sendStream << zombieCount << "\n";
				for (auto& kv : zombieMap)
				{
					kv.second->SerializeData(sendStream);
				}

				EnterCriticalSection(&critsecPlayerInfo);
				Broadcast(sendStream);
				LeaveCriticalSection(&critsecPlayerInfo);
				packetFlag = false;
				sendFlag = false;
				zombieThreadElapsedTime = 0;
			}
			zombieCount = 0;
			LeaveCriticalSection(&critsecZombieInfo);
		}
		zombieThreadElapsedTime += 0.008f;
		Sleep(8);
	}
}
```
<br>
    </div>
</details>

---

### ⚙패킷을 타입에 따라 처리하는 함수 정의
### 📄Code
<details>
    <summary> key가 패킷 타입인 맵에 패킷 별 처리를 수행하는 함수 포인터 저장 </summary>
    <div markdown="1">

```c++
bool GameServer::InitializeServer()
{
	bool result = IOCPServer::InitializeServer();
	if (!result) 
		return result;

	itemManager = make_unique<ItemManager>(DestroyItem);

	itemManager->GetPlayerInfo(playerInfo);

	// 로그인
	packetCallbacks[EPacketType::SIGNUP]						= SignUp;
	packetCallbacks[EPacketType::LOGIN]						= Login;

	// 플레이어 동기화
	packetCallbacks[EPacketType::SPAWN_PLAYER]					= SpawnNewPlayerInGameMap;
	packetCallbacks[EPacketType::SYNCH_PLAYER]					= SynchronizePlayerInfo;
	packetCallbacks[EPacketType::PLAYER_RESPAWN]					= RespawnPlayer;

	// 플레이어 좀비 레슬링
	packetCallbacks[EPacketType::WRESTLING_RESULT]					= ProcessPlayerWrestlingResult;

	// 플레이어 Sphere Collision에 좀비가 오버랩 되었을 경우 (좀비의 플레이어 감지)
	packetCallbacks[EPacketType::ZOMBIE_IN_RANGE]					= ProcessInRangeZombie;
	packetCallbacks[EPacketType::ZOMBIE_OUT_RANGE]					= ProcessOutRangeZombie;

	// 좀비의 플레이어 공격  
	packetCallbacks[EPacketType::ZOMBIE_HITS_ME]					= ProcessZombieHitResult;

	// 플레이어의 인벤토리의 아이템 그리드 위치 변경
	packetCallbacks[EPacketType::ITEM_GRID_POINT_UPDATE]			        = UpdatePlayerItemGridPoint;

	// 플레이어의 공격 동기화
	packetCallbacks[EPacketType::ACTIVATE_WEAPON_ABILITY]			        = ActivateWeaponAbility;
	packetCallbacks[EPacketType::ATTACK_RESULT]					= ProcessPlayerAttackResult;
	packetCallbacks[EPacketType::KICKED_CHARACTERS]					= ProcessKickedCharacters;
	packetCallbacks[EPacketType::PROJECTILE]					= ReplicateProjectile;
	
	// 아이템 동기화
	packetCallbacks[EPacketType::PICKUP_ITEM]					= SynchronizeItemPickingUp;
	packetCallbacks[EPacketType::DROP_ITEM]						= SynchronizeItemDropping;
	packetCallbacks[EPacketType::EQUIP_ITEM]					= SynchronizeItemEquipping;
	packetCallbacks[EPacketType::UNEQUIP_ITEM]					= SynchronizeItemUnequipping;
	packetCallbacks[EPacketType::DROP_EQUIPPED_ITEM]				= SynchronizeEquippedItemDropping;
	packetCallbacks[EPacketType::ARM_WEAPON]					= SynchronizeWeaponArming;
	packetCallbacks[EPacketType::DISARM_WEAPON]					= SynchronizeWeaponDisarming;
	packetCallbacks[EPacketType::CHANGE_WEAPON]					= SynchronizeWeaponChanging;
	packetCallbacks[EPacketType::USING_ITEM]					= SynchronizeItemUsing;

	InitializeCriticalSection(&critsecPlayerInfo);

	return true;
}
```
<br>
    </div>
</details>

---

### ⚙플레이어, 좀비, 아이템과 같은 게임 내 모든 객체의 동작과 정보를 처리
### 📄Code
<details>
    <summary> 플레이어 정보 동기화 함수 </summary>
    <div markdown="1">

```c++
void GameServer::SynchronizePlayerInfo(SocketInfo* socketInfo, stringstream& recvStream)
{
	EnterCriticalSection(&critsecPlayerInfo);

	const int clientNumber = socketInfo->number;
	if (playerMap.find(clientNumber) == playerMap.end())
	{
		LeaveCriticalSection(&critsecPlayerInfo);
		return;
	}

	playerMap[clientNumber]->DeserializeData(recvStream);
        // 플레이어가 좀비와 레슬링 후 wait 상태일 경우 wait 타이머 작동
	playerMap[clientNumber]->Waiting();
	
	int count = 0;
	stringstream sendStream, dataStream;
	for (auto& kv : playerMap)
	{
		if (kv.first == clientNumber || kv.second->GetIsDead())
			continue;
		dataStream << kv.first << "\n";
		kv.second->SerializeData(dataStream);
		count++;
	}
	sendStream << static_cast<int>(EPacketType::SYNCH_PLAYER) << "\n";
	sendStream << count << "\n";
	sendStream << dataStream.str();

	LeaveCriticalSection(&critsecPlayerInfo);

	Send(socketInfo, sendStream);
}
```
<br>
    </div>
</details>

---

- 처리한 데이터를 클라이언트들에 전송하여 동기화하거나 DB에 저장