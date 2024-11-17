### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 1000
| 1         | alliance    | easy       | 1000
| 2         | alliance    | medium     | 1000
| 3         | alliance    | hard       | 1000
| 4         | empire      | easy       | 1000
| 5         | empire      | medium     | 1000
| 6         | empire      | hard       | 1000
| 7         | multiplayer |    -       | 1000

### usage
```c++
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