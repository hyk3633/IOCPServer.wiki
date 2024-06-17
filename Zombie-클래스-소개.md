# GameServer (Character 클래스를 상속)
### ⚙상태 갱신
- 좀비 워커 스레드에서 루프 마다 UPdate 함수를 호출하여 상태를 갱신

### 📄Code

<details>
    <summary> 상태 갱신 </summary>
    <div markdown="1">

```c++
void Zombie::Update()
{
	if (stateEnum == EZombieState::IDLE)
	{
		zombieState->Update(shared_from_this());
	}
	else if (auto targetPlayer = targetWeakPtr.lock())
	{
		if (targetPlayer->GetIsDead())
		{
			targetWeakPtr.reset();
			ChangeState();
		}
		else
		{
			zombieState->Update(shared_from_this());
		}
	}
	else
	{
		ChangeState();
	}
}

void Zombie::ChangeState()
{
	zombieState->ChangeState(shared_from_this());
}

void Zombie::SetZombieState(ZombieState* newState)
{
	zombieState = newState;
	stateEnum = zombieState->GetStateEnum();
	MaskToInfoBit(ZIBT::State);
}
```
<br>
    </div>
</details>

---

### ⚙플레이어 탐색
- 가장 가까운 플레이어 탐색
### 📄Code

<details>
    <summary> 플레이어 탐색 </summary>
    <div markdown="1">

```c++
bool Zombie::FindNearestPlayer()
{
	if (inRangePlayerMap.empty())
		return false;

	vector<int> targetsToRemove;

	float minDist = 10000.f;
	int nearestNumber = -1;
	for (auto& kv : inRangePlayerMap)
	{
		if (auto player = kv.second.lock())
		{
			Vector3D toTarget = player->GetLocation() - GetLocation();
			const float angleDegree = RadiansToDegrees(Acos(DotProduct(toTarget.Normalize(), GetForwardVector())));
			if (angleDegree < 60.f)
			{
				const float dist = toTarget.GetMagnitude();
				if (dist < minDist)
				{
					minDist = dist;
					nearestNumber = kv.first;
				}
				if (dist > 1200.f)
				{
					targetsToRemove.push_back(kv.first);
				}
			}
		}
		else
		{
			inRangePlayerMap.erase(kv.first);
		}
	}

	for (const int number : targetsToRemove)
	{
		RemoveInRangePlayer(number);
	}

	if (nearestNumber == -1)
	{
		if (targetWeakPtr.lock())
		{
			return true;
		}
		else
		{
			return false;
		}
	}
	else
	{
		if (auto shPtr = inRangePlayerMap[nearestNumber].lock())
		{
			if (shPtr->GetIsDead() == false)
			{
				SetTargetPlayer(shPtr);
				return true;
			}
		}
		else
		{
			RemoveInRangePlayer(nearestNumber);
			return FindNearestPlayer();
		}
	}
}
```
<br>
    </div>
</details>

---

### ⚙이동
- PathManager가 전달하는 위치와 현재 위치의 보간 값만큼 이동
### 📄Code

<details>
    <summary> 이동 </summary>
    <div markdown="1">

```c++
void Zombie::AddMovement(const Vector3D& direction, const Vector3D& dest, const float speed)
{
	Vector3D location = GetLocation();
	const float maxStep = speed * interval;
	if ((dest - location).GetMagnitude() > maxStep)
	{
		location = location + (direction * speed * interval);
	}
	else
	{
		location = dest;
	}
	location.Truncate();

	SetLocation(location);
	MaskToInfoBit(ZIBT::Location);
}
```
<br>
    </div>
</details>

---

### ⚙상태 정보 직렬화
- 갱신된 정보만 직렬화하고 비트마스킹으로 패킷에 어떤 정보가 담겼는지 알려줌
### 📄Code

<details>
    <summary> 직렬화 </summary>
    <div markdown="1">

```c++
void Zombie::MaskToInfoBit(const ZIBT bitType)
{
	sendInfoBitMask |= (1 << static_cast<int>(bitType));
}

void Zombie::SaveInfoToPacket(ostream& stream, const int bitType)
{
	ZIBT type = static_cast<ZIBT>(bitType);
	switch (type)
	{
	case ZIBT::Location:
	{
		SerializeLocation(stream);
		break;
	}
	case ZIBT::Rotation:
	{
		SerializeRotation(stream);
		break;
	}
	case ZIBT::State:
	{
		stream << static_cast<int>(stateEnum) << "\n";
		break;
	}
	case ZIBT::TargetNumber:
	{
		if (auto targetSharedPtr = targetWeakPtr.lock())
			stream << targetSharedPtr->GetNumber() << "\n";
		break;
	}
	case ZIBT::NextLocation:
	{
		stream << nextLocation;
		break;
	}
	}
}
```
<br>
    </div>
</details>

---
