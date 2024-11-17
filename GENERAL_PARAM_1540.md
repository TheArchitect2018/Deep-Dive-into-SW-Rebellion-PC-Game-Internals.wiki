### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 9
| 1         | alliance    | easy       | 9
| 2         | alliance    | medium     | 9
| 3         | alliance    | hard       | 9
| 4         | empire      | easy       | 9
| 5         | empire      | medium     | 9
| 6         | empire      | hard       | 9
| 7         | multiplayer |    -       | 9

### usage
```c++
uint sub_58b5c0(void *param_1, int *param_2)
{
  int *piVar1;
  int iVar2;
  int iVar3;
  
  *param_2 = 0;
  piVar1 = param_1->field0_0x0;
  if (piVar1 != (int *)0x0) {
    // call callbacks
    iVar2 = (**(code **)(*piVar1 + 0x1c4))();
    iVar3 = (**(code **)(*piVar1 + 0x1c0))();
    *param_2 = iVar3 - iVar2;
    return 1;
  }
  piVar1 = param_1->field1_0x4;
  if (piVar1 != (int *)0x0) {
    // call callbacks
    iVar2 = (**(code **)(*piVar1 + 0x1e4))();
    iVar3 = (**(code **)(*piVar1 + 0x1d8))();
    *param_2 = iVar3 - iVar2;
    return 1;
  }
  if (param_1->field2_0x8 != 0) {                   
    *param_2 = GENERAL_PARAM_1540;
    return 1;
  }
  if (param_1->field3_0xc != 0) {
    *param_2 = GENERAL_PARAM_1541;
  }
  return 1;
}
```