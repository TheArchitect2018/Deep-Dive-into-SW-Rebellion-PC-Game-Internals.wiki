### summary
unknown, divisor

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 3
| 1         | alliance    | easy       | 3
| 2         | alliance    | medium     | 3
| 3         | alliance    | hard       | 3
| 4         | empire      | easy       | 3
| 5         | empire      | medium     | 3
| 6         | empire      | hard       | 3
| 7         | multiplayer |    -       | 3

### usage
```c++
uint sub_55b0e0(int param_1, int param_2, int *param_3)
{
  // param_2 / 3 + param_1 / 3
  *param_3 = param_2 / GENERAL_PARAM_6155 + param_1 / GENERAL_PARAM_6154;
  return 1;
}

uint sub_56cd60(void *param_1, int *param_2)
{
  int iVar1;
  int iVar2;
  uint uVar3;
  
  iVar1 = (**(code **)(param_1->field0_0x0 + 0x1f0))(); // callback
  iVar2 = (**(code **)(param_1->field0_0x0 + 0x1e0))(); // callback
  uVar3 = sub_55b0e0(iVar2, iVar1, param_2);
  return uVar3;
}
``