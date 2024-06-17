# ZombieState
### ⚙좀비 스태이트
- 스테이트 패턴을 사용하여 구현한 추상 클래스 구조
- ChangeState(), Update(), GetStateEnum() 3개의 순수 가상 함수를 제공
- ChangeState() : 좀비의 스테이트를 전환할 때 호출되는 함수로, 각 스테이트 객체는 다른 스테이트 객체로 전환할 자신만의 로직을 구현함
- Update() : 좀비 워커 스레드에서 매 루프 마다 호출되는 함수로, 각 스테이트가 갱신시 Zombie 클래스에서 호출해야 하는 내용을 구현함
- GetStateEnum() : 자신의 상태를 의미하는 Enum 값을 반환
- 기본, 추적, 공격, 잡기, 물기, 막힘, 대기의 7가지 상태가 있음
- 각 상태는 순수 가상 함수를 오버라이딩하여 Zombie 클래스에 구현된 함수를 호출함
### 📄Code

<details>
    <summary> ZombieState </summary>
    <div markdown="1">

```c++
class Zombie;

class ZombieState
{
public:

	ZombieState() = default;

	virtual ~ZombieState() = default;

	virtual void ChangeState(std::shared_ptr<Zombie> zombie) = 0;

	virtual void Update(std::shared_ptr<Zombie> zombie) = 0;

	virtual EZombieState GetStateEnum() = 0;

};
```
<br>
    </div>
</details>

---

### ⚙ChaseState
- ZombieState를 상속받아 좀비의 플레이어 추적을 구현하는 스테이트 클래스
- 좀비가 플레이어를 감지한 경우 좀비가 플레이어를 향해 이동하는 로직을 수행
### 📄Code

<details>
    <summary> ChaseState </summary>
    <div markdown="1">

```c++
void ChaseState::ChangeState(shared_ptr<Zombie> zombie)
{
        // 근처에 플레이어가 없으면 기본 상태로 전환
	if (zombie->FindNearestPlayer() == false)
	{
		zombie->SetZombieState(IdleState::GetInstance());
	}
	else
	{
		auto targetPlayer = zombie->GetTargetPlayer();
                // 타겟 플레이어가 레슬링 가능한 상태면 잡기 상태로 전환
		if (targetPlayer->GetWrestleState() == EWrestleState::ABLE)
		{
			zombie->SetZombieState(GrabState::GetInstance());
		}
                // 그렇지 않으면 공격 상태로 전환
		else
		{
			zombie->SetZombieState(AttackState::GetInstance());
		}
	}
}

void ChaseState::Update(shared_ptr<Zombie> zombie)
{
	zombie->UpdatePathfindingTime();

	auto targetPlayer = zombie->GetTargetPlayer();
	if (targetPlayer)
	{
		const float distance = zombie->GetLocation().GetDistance(targetPlayer->GetLocation());
                // 플레이어와의 거리가 70 이내면 공격 또는 잡기 상태로 전환
		if (distance <= 70.f)
		{
			if (targetPlayer->GetWrestleState() == EWrestleState::ABLE)
			{
				zombie->SetZombieState(GrabState::GetInstance());
			}
			else
			{
				zombie->SetZombieState(AttackState::GetInstance());
			}
		}
                // 플레이어와의 거리가 1200 이하면 이동
		else if (distance > 70.f && distance <= 1200.f)
		{
			zombie->ProcessMovement();
		}
                // 그 이상이면 기본 상태로 전환
		else
		{
			zombie->SetZombieState(IdleState::GetInstance());
		}
	}
        // 타겟 플레이어가 없으면 기본 상태로 전환
	else
	{
		zombie->SetZombieState(IdleState::GetInstance());
	}
}

EZombieState ChaseState::GetStateEnum()
{
	return EZombieState::CHASE;
}
```
<br>
    </div>
</details>

---