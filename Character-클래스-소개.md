# Character
### ⚙캐릭터 정보 저장 및 (역)직렬화
- 플레이어, 좀비와 같은 캐릭터들의 고유번호, 위치, 회전 값을 보유
- 해당 정보 값의 Getter, Setter 함수 제공 및 직렬화, 역직렬화 함수 제공
### 📄Code

<details>
    <summary> Character.h </summary>
    <div markdown="1">

```c++
class Character
{
public:

	Character() = default;

	Character(const int num);

	virtual ~Character() = default;

	inline int GetNumber() const { return number; }

	Vector3D GetForwardVector();

	void SetLocation(const Vector3D& loc);

	inline Vector3D GetLocation() const { return location; }

	void SetRotation(const Rotator& rot);

	inline Rotator GetRotation() const { return rotation; }

	void SerializeLocation(std::ostream& stream);

	void DeserializeLocation(std::istream& stream);

	void SerializeRotation(std::ostream& stream);

	void DeserializeRotation(std::istream& stream);

	virtual void SerializeData(std::ostream& stream) = 0;

	virtual void TakeDamage(const float damage) = 0;

private:

	int number;

	Vector3D location;

	Rotator rotation;

};
```
<br>
    </div>
</details>

<details>
    <summary> Character.cpp </summary>
    <div markdown="1">

```c++

Character::Character(const int num) : number(num)
{

}

Vector3D Character::GetForwardVector()
{
	return rotation.GetForwardVector();
}

void Character::SetLocation(const Vector3D& loc)
{
	location = loc;
}

void Character::SetRotation(const Rotator& rot)
{
	rotation = rot;
}

void Character::SerializeLocation(ostream& stream)
{
	stream << location;
}

void Character::DeserializeLocation(istream& stream)
{
	stream >> location;
}

void Character::SerializeRotation(ostream& stream)
{
	stream << rotation;
}

void Character::DeserializeRotation(istream& stream)
{
	stream >> rotation;
}
```
<br>
    </div>
</details>
