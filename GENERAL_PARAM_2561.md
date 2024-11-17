### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 1
| 1         | alliance    | easy       | 1
| 2         | alliance    | medium     | 1
| 3         | alliance    | hard       | 1
| 4         | empire      | easy       | 1
| 5         | empire      | medium     | 1
| 6         | empire      | hard       | 1
| 7         | multiplayer |    -       | 1

### usage
```c++
void sub_4f0ea0(void *this, uint param_1, void *param_2)
{
  uint uVar1;
  
  uVar1 = GENERAL_PARAM_2561;
  if ((*(byte *)((int)this + 0xac) & 4) == 0) {
    uVar1 = GENERAL_PARAM_2562;
  }
  uVar1 = FUN_0053e210(0x388, uVar1, this, (*(int *)((int)this + 0x54) + 0x18), param_2);
  return uVar1;
}

uint sub_4eeaf0(void *this, void *param_1, void *param_2)
{
  int iVar1;
  uint uVar2;
  
  iVar1 = sub_55a4c0(this, param_1, param_2);
  if (iVar1 != 0) {
    uVar2 = GENERAL_PARAM_2561;
    if ((this->field168_0xac & 4) == 0) {
      uVar2 = GENERAL_PARAM_2562;
    }
    sub_53e9a0((this->field84_0x54 + 0x18), uVar2);
    sub_53e9a0((this->field84_0x54 + 0x28), GENERAL_PARAM_2584);
    sub_53e9e0((this->field84_0x54 + 0x28), GENERAL_PARAM_2585);
    sub_53e9a0((this->field84_0x54 + 0x20), GENERAL_PARAM_2582);
    sub_53e9e0((this->field84_0x54 + 0x20), GENERAL_PARAM_2583);
    uVar1 = sub_4ee410(this, param_2);
  }
  return uVar1;
}
```
