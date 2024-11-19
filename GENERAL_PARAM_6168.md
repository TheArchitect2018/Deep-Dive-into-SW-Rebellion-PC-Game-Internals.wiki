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
uint sub_572cc0(void *this, int param_1, int param_2, int param_3, void *param_4)
{
  bool bVar1;
  uint success;
  int iVar2;
  uint uVar3;
  
  uVar3 = 1;
  param_3 = 0;

  success = sub_53ca50(param_2);  // get_random(99) < param_2
  if (success != 0) {

    param_3 = 1;
    
    iVar2 = sub_520a40(this, 3, param_4);
    uVar3 = (iVar2 != 0);
    
    iVar2 = (**(code **)(*(int *)param_1 + 0x1d8))(); // callback
    if (iVar2 != 0) {

      iVar2 = sub_5326a0(param_1, *(param_1 + 0x5a) + GENERAL_PARAM_6167, param_4);
      if ((iVar2 == 0) || (uVar3 == 0)) {
        bVar1 = false;
      }
      else {
        bVar1 = true;
      }

      iVar2 = sub_5328a0(param_1, *(param_1 + 0x62) + GENERAL_PARAM_6168, param_4);
      if ((iVar2 != 0) && (bVar1)) {
        return 1;
      }
      uVar3 = 0;
    }
  }
  return uVar3;
}
```