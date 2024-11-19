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
uint sub_568340(void *this, int param_1, int param_2, int param_3, void *param_4)
{
  bool bVar1;
  int iVar2;
  uint success;
  uint uVar3;
  void *local_4;
  
  local_4 = NULL;
  iVar2 = sub_584d30(this, &local_4);
  if (local_4 == NULL) {
    return (iVar2 != 0);
  }

  success = local_4->field133_0x88 & 4;
  if ((success == 0) || ((iVar2 != 0) == 0)) {
    uVar3 = 0;
  }
  else {
    uVar3 = 1;
  }

  if (success == 0) {
    return uVar3;
  }

  success = sub_53ca50(param_2); // get_random(99) < param_2
  if (success == 0) {
    return uVar3;
  }

  param_3 = 1;

  // get_random(GENERAL_PARAM_6188)+GENERAL_PARAM_6187 or get_random(GENERAL_PARAM_6190)+GENERAL_PARAM_6189
  iVar2 = sub_55b2e0(this->field33_0x24 >> 6 & 3, local_4->field_0x24 >> 6 & 3); 

  // calculates core weak support and percentages GENERAL_PARAM_7681
  success = sub_50bb60(local_4, iVar2, this->field33_0x24 >> 6 & 3, param_4); 
  if ((success == 0) || (uVar3 == 0)) {
    bVar1 = false;
  }
  else {
    bVar1 = true;
  }

  if ((local_4->field133_0x88 & 4) != 0) {

    iVar2 = sub_50ba80(local_4, param_4);
    if ((iVar2 == 0) || (!bVar1)) {
      bVar1 = false;
    }
    else {
      bVar1 = true;
    }
  }

  if ((local_4->field133_0x88 & 4) == 0) {
    
    iVar2 = sub_520a40(this, 3, param_4);
    if ((iVar2 != 0) && (bVar1)) {
      success = 1;
      goto LAB_00568459;
    }
  }
  else {

    iVar2 = sub_520a40(this, 2, param_4);
    if ((iVar2 != 0) && (bVar1)) {
      success = 1;
      goto LAB_00568459;
    }
  }
  success = 0;

LAB_00568459:

  // call callback 
  if ((this->field90_0x60 == 3) && (iVar2 = (**(code **)(*(int *)param_1 + 0x1d8))(), iVar2 != 0)) {

    iVar2 = AutoClass3::FUN_00532920(param_1, *(param_1 + 0x64) + GENERAL_PARAM_6161, param_4);
    if ((iVar2 != 0) && (success != 0)) {
      return 1;
    }
    success = 0;
  }
  return success;
}
``