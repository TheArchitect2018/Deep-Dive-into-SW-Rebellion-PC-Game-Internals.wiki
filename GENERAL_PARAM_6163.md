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
int sub_5755a0(void *this, int param_1, uint param_2, int param_3, void *param_4)
{
  void *pvVar1;
  uint success;
  int iVar3;
  void *puVar4;
  int iVar4;
  bool bVar5;
  
  iVar3 = param_3;
  iVar4 = 1;
  param_3 = 0;
  
  success = sub_53ca50(param_2); // get_random(99) < param_2
  pvVar1 = param_4;
  if (success != 0) {
    iVar3 = 1;
    iVar3 = sub_520a40(this, 3, param_4);
    bVar5 = iVar3 != 0;
    
    iVar3 = (**(code **)(*(int *)param_1 + 0x1d8))(); // callback
    if (iVar3 != 0) {

      iVar3 = sub_5328a0(param_1, *(param_1 + 0x62) + GENERAL_PARAM_6163, pvVar1);
      if ((iVar3 == 0) || (!bVar5)) {
        bVar5 = false;
      }
      else {
        bVar5 = true;
      }
    }

    param_3 = 0;

    iVar3 = sub_5852a0(this, &param_3);
    if ((iVar3 == 0) || (!bVar5)) {
      iVar4 = 0;
    }
    else {
      iVar4 = 1;
    }

    if (param_3 != 0) {

      puVar4 = make_id(param_1, &param_2);

      iVar3 = (**(code **)(*(int *)param_3 + 0x20c))(puVar4, pvVar1); // callback
      if ((iVar3 == 0) || (iVar4 == 0)) {
        iVar4 = 0;
      }
      else {
        iVar4 = 1;
      }
    }
  }
  return iVar4;
}
```