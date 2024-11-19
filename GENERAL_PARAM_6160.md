### summary
uprising related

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
uint sub_570170(void *this, void *param_1, int param_2, int param_3, void *param_4)
{
  bool bVar1;
  int iVar2;
  uint uVar3;
  uint uVar4;
  void *local_4;
  
  local_4 = NULL;
  iVar2 = sub_584d30(this, &local_4); // retrieve system?
  uVar4 = (iVar2 != 0);
  if (local_4 == NULL) {
    return uVar4;
  }

  uVar3 = sub_53ca50(param_2); // get_random(99) < param_2
  if (uVar3 == 0) {
    return uVar4; // if uVar3 is false return back to caller
  }

  param_3 = 1;
  
  iVar2 = sub_50c1a0(local_4, param_4); // trigger/create uprising mission
  if ((iVar2 == 0) || (uVar4 == 0)) {
    bVar1 = false;
  }
  else {
    bVar1 = true;
  }

  uVar4 = this->field33_0x24 >> 6 & 3;
  if (uVar4 == 3) {
    uVar4 = 3;
  }
  else {
    uVar4 = 2 - (uVar4 != 1);
  }

  if (((local_4->field_0x84 >> 2 & 3) == uVar4) || (iVar2 = sub_5081a0(local_4, local_4->field33_0x24 >> 6 & 3, 1), iVar2 != 0)) {

    iVar2 = sub_520a40(this, 2, param_4);
    if ((iVar2 != 0) && (bVar1)) {
      uVar4 = 1;
      goto LAB_00570254;
    }
  }
  else {

    iVar2 = sub_520a40(this, 3, param_4);
    if ((iVar2 != 0) && (bVar1)) {
      uVar4 = 1;
      goto LAB_00570254;
    }
  }

  uVar4 = 0;

LAB_00570254:

  // calls callback
  if ((this->field90_0x60 == 3) && (iVar2 = (**(code **)(param_1->field0_0x0 + 0x1d8))(), iVar2 != 0)) {

    iVar2 = sub_532920(param_1, param_1->field97_0x64 + GENERAL_PARAM_6160, param_4);
    if ((iVar2 != 0) && (uVar4 != 0)) {
      return 1;
    }
    uVar4 = 0;
  }
  return uVar4;
}
```