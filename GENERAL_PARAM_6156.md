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
uint sub_572750(void *this, void *param_1, int param_2, int *param_3, void *param_4)
{
  uint uVar1;
  int iVar2;
  uint uVar3;
  
  uVar3 = 1;
  uVar1 = sub_53ca50(param_2); // get_random(99) < param_2
  if (uVar1 != 0) {
    *param_3 = 1;
    iVar2 = sub_520a40(this,3, param_4);
    uVar3 = (iVar2 != 0);
    iVar2 = (**(code **)(param_1->field0_0x0 + 0x1d8))(); // callback
    if (iVar2 != 0) {
      iVar2 = sub_532620(param_1, param_1->field85_0x58 + GENERAL_PARAM_6156, param_4);
      if ((iVar2 != 0) && (uVar3 != 0)) {
        return 1;
      }
      uVar3 = 0;
    }
  }
  return uVar3;
}

``