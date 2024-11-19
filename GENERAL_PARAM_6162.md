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
int sub_569570(void *this, int *param_1, uint param_2, int param_3, void *param_4)
{
  void *pAVar1;
  uint success;
  int iVar2;
  uint *puVar3;
  int iVar4;
  
  iVar2 = param_3;
  iVar4 = 1;
  param_3 = 0;
  
  success = sub_53ca50(param_2); // get_random(99) < param_2
  pAVar1 = param_4;
  if (success != 0) {
    iVar2 = 1;
    sub_520a40(this, 3, param_4);
    
    iVar2 = (**(code **)(*param_1 + 0x1d8))();  // callback
    if (iVar2 != 0) {
      sub_5328a0(param_1, (&param_1->field66_0x60 + 2) + GENERAL_PARAM_6162, pAVar1);
    }

    param_3 = 0;
    
    iVar4 = sub_5852a0(this, &param_3);
    if (param_3 != 0) {
      
      puVar3 = AutoClass69::make_id(param_1, &param_2);
      
      iVar2 = (**(code **)(*(int *)param_3 + 0x210))(puVar3, pAVar1); // callback
      if ((iVar2 == 0) || (iVar4 == 0)) {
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