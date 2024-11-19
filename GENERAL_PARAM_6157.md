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
int sub_571c00(void *this, void *param_1, int param_2, int *param_3, void *param_4)
{
  void *puVar1;
  void *pvVar2;
  uint uVar3;
  int iVar4;
  int iVar5;
  
  puVar1 = param_3;
  iVar5 = 1;
  *param_3 = 0;

  uVar3 = sub_571c19(param_2); // get_random(99) < param_2
  pvVar2 = param_4;
  if (uVar3 != 0) {
    *puVar1 = 1;
    iVar5 = sub_520a40(this, 3, param_4);
    param_3 = NULL;
    uVar3 = sub_520230(this,&param_3);
    if ((uVar3 == 0) || (iVar5 == 0)) {
      iVar5 = 0;
    }
    else {
      iVar5 = 1;
    }
    if ((param_3 != NULL) && (((this->field33_0x24 ^ param_3[9]) & 0xc0) != 0)) {
      iVar4 = (**(code **)(param_1->field0_0x0 + 0x1d8))(); // callback
      if (iVar4 != 0) {
        iVar4 = sub_5326a0(param_1, param_1->field87_0x5a + GENERAL_PARAM_6157, pvVar2);
        if ((iVar4 != 0) && (iVar5 != 0)) {
          return 1;
        }
        iVar5 = 0;
      }
    }
  }
  return iVar5;
}
``