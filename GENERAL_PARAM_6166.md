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
uint sub_568a20(void *this, int param_1, int param_2, int param_3, void *param_4)
{
  bool bVar1;
  uint success;
  int iVar3;
  uint uVar4;
  
  uVar4 = 1;
  param_3 = 0;
  
  success = sub_53ca50(param_2); // get_random(99) < param_2
  if (success != 0) {
    
    param_3 = 1;
    iVar3 = sub_520a40(this, 3, param_4);
    uVar4 = (iVar3 != 0);

    iVar3 = (**(code **)(*(int *)param_1 + 0x1d8))(); // callback
    if (iVar3 != 0) {

      iVar3 = sub_5326a0(param_1, *(param_1 + 0x5a) + GENERAL_PARAM_6165, param_4);
      if ((iVar3 == 0) || (uVar4 == 0)) {
        bVar1 = false;
      }
      else {
        bVar1 = true;
      }

      iVar3 = AutoClass3::FUN_005328a0(param_1, *(param_1 + 0x62) + GENERAL_PARAM_6166, param_4);
      if ((iVar3 != 0) && (bVar1)) {
        return 1;
      }
      uVar4 = 0;
    }
  }
  return uVar4;
}
```