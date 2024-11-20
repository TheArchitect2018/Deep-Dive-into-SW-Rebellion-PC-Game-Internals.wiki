### summary
unknown

### values
game_type |   side      | difficulty | value
| :---:   |   :---:     | :---:      | :---:
| 0       |    -        |   -        | 30
| 1       | alliance    | easy       | 30
| 2       | alliance    | medium     | 30
| 3       | alliance    | hard       | 30
| 4       | empire      | easy       | 30
| 5       | empire      | medium     | 30
| 6       | empire      | hard       | 30
| 7       | multiplayer |   -        | 30

### usage
```c++
int sub_50fbe0(void *this, uint param_1, uint param_2, void *param_3)
{
  bool bVar1;
  void *pAVar2;
  uint uVar3;
  int iVar4;
  
  pAVar2 = param_3;
  iVar4 = 1;

  if (GLOBAL_GAME_INIT_COMPLETE != 0) {

    uVar3 = sub_50a780(this, param_3);
    iVar4 = sub_50a710(this, pAVar2);
    if ((iVar4 == 0) || (uVar3 == 0)) {
      bVar1 = false;
    }
    else {
      bVar1 = true;
    }

    iVar4 = sub_50a3a0(this, pAVar2);
    if ((iVar4 == 0) || (!bVar1)) {
      bVar1 = false;
    }
    else {
      bVar1 = true;
    }

    iVar4 = sub_50a430(this, pAVar2);
    if ((iVar4 == 0) || (!bVar1)) {
      iVar4 = 0;
    }
    else {
      iVar4 = 1;
    }

    if ((this->field124_0x88 & 0x20) != 0) {
      
      uVar3 = sub_508af0(this, &param_3);
      if ((uVar3 == 0) || (iVar4 == 0)) {
        bVar1 = false;
      }
      else {
        bVar1 = true;
      }

      uVar3 = GENERAL_PARAM_7694; // 30
      if (param_3 == NULL) {
        uVar3 = GENERAL_PARAM_7696; // 30
      }

      uVar3 = sub_53e210(0x386, uVar3, this, (this->field81_0x54 + 0x30), pAVar2);
      if ((uVar3 != 0) && (bVar1)) {
        return 1;
      }

      iVar4 = 0;
    }
  }
  return iVar4;
}
```