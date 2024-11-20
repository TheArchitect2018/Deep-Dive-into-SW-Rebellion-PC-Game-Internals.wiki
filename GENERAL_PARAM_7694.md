### summary
unknown, max value 32767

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
uint sub_50d370(void *this, void *param_1, uint id)
{
  int iVar1;
  uint uVar2;
  void *pAVar3;
  unknown_struct local_28;
  
  iVar1 = id;
  
  uVar2 = sub_4f8330(this, param_1, id);
  if (uVar2 != 0) {

    id = 0xa2000006; // SHIPYARD;

    pAVar3 = sub_4f6ef0(this, &id, this->field33_0x24 >> 6 & 3, iVar1, 1, 1);
    
    uVar2 = (pAVar3 != NULL);
    if (uVar2 != 0) {

      id = 0xa4000007; // TRAINING;

      pAVar3 = sub_4f6ef0(this, &id, this->field33_0x24 >> 6 & 3, iVar1, 1, 1);
      
      uVar2 = (pAVar3 != NULL);
      if (uVar2 != 0) {

        id = 0xa0000005; // CONSTRUCTION;

        pAVar3 = sub_4f6ef0(this, &id, this->field33_0x24 >> 6 & 3, iVar1, 1, 1);
        
        uVar2 = (pAVar3 != NULL);
        if (uVar2 != 0) {
          sub_53e9a0((this->field75_0x54 + 0x18), GENERAL_PARAM_7699); // 20
          sub_53e9e0((this->field75_0x54 + 0x18), GENERAL_PARAM_7700); // 20
          sub_53e9a0((this->field75_0x54 + 0x20), GENERAL_PARAM_7698); // 30
          sub_53e9a0((this->field75_0x54 + 0x28), GENERAL_PARAM_7692); // 1000
          sub_53e9a0((this->field75_0x54 + 0x30), GENERAL_PARAM_7694); // 30
          sub_53e9a0((this->field75_0x54 + 0x38), GENERAL_PARAM_7701); // 30
          sub_53e9e0((this->field75_0x54 + 0x38), GENERAL_PARAM_7702); // 70
          sub_53e9a0((this->field75_0x54 + 0x40), GENERAL_PARAM_7703); // 30
          sub_53e9e0((this->field75_0x54 + 0x40), GENERAL_PARAM_7704); // 970

          sub_4fc610(&local_28, iVar1); // copy from uVar1 to local_28

          local_28.field5_0x14 = sub_4fc4b0();

          uVar2 = sub_50b990(this, 3, param_1, &local_28);
          
          // set destructor fn to sub_4fc5f0()
          sub_4fc690(&local_28);
        }
      }
    }
  }
  return uVar2;
}

int sub_53e9a0(void *this, int param_1)
{
  uint uVar1;
  
  if (32767 < param_1) {
    param_1 = 32767;
  }

  uVar1 = this->field1_0x4;

  if (uVar1 >> 0x10 != param_1) {

    uVar1 = uVar1 & 0xffff | param_1 << 0x10;

    this->field1_0x4 = uVar1;
    this->field0_0x0 = this->field0_0x0 + 1;

    if (param_1 < 0) {
      uVar1 = sub_53e970(this, 0);
    }
  }
  return uVar1;
}
```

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