### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 4
| 1         | alliance    | easy       | 4
| 2         | alliance    | medium     | 4
| 3         | alliance    | hard       | 4
| 4         | empire      | easy       | 4
| 5         | empire      | medium     | 4
| 6         | empire      | hard       | 4
| 7         | multiplayer |    -       | 4

### usage
```c++
uint sub_4ff850(void)
{
  return GENERAL_PARAM_2048;
}
```

While the above function simply returns the parameter value, it is called 34 times throughout the code (too many to list here). One notable instance is in sub_500a80() after processing the cscrht_table results. 

```c++
uint sub_500a80(void *this, int param_1, uint param_2, void *param_3)
{
  int iVar1;
  int iVar2;
  uint uVar3;
  uint value;
  uint pAStack_4;
  uint n;
  
  pAStack_4 = (uint)this;
  iVar1 = (**(code **)(this->field0_0x0 + 0x274))();
  iVar2 = (**(code **)(this->field0_0x0 + 0x248))();
  uVar3 = get_value_from_cscrht_table(iVar2 - iVar1, param_1, &pAStack_4);
  if (uVar3 != 0) {
    if (((int)pAStack_4 < 1) || (7 < (int)pAStack_4)) {
      uVar3 = 0;
    }
    else {
      uVar3 = 1;
    }
  }
  if (uVar3 != 0) {
    switch(pAStack_4) {
    case 2:
      n = this->field97_0x64;
      value = sub_4ff850();
      if (value != (n & 0xf)) {
        iVar1 = FUN_005006d0(this,(this->field97_0x64 & 0xf) + 1,param_3);
        return (uint)(iVar1 != 0);
      }
      break;
    case 3:
      n = this->field97_0x64;
      value = sub_4ff850();
      if (value != (n >> 4 & 0xf)) {
        iVar1 = FUN_00500760(this,(this->field97_0x64 >> 4 & 0xf) + 1,param_3);
        return (uint)(iVar1 != 0);
      }
      break;
    case 4:
      n = this->field97_0x64;
      value = sub_4ff850();
      if (value != (n >> 8 & 0xf)) {
        iVar1 = FUN_00500800(this,(this->field97_0x64 >> 8 & 0xf) + 1,param_3);
        return (uint)(iVar1 != 0);
      }
      break;
    case 5:
      n = this->field97_0x64;
      value = sub_4ff850();
      if (value != (n >> 0xc & 0xf)) {
        iVar1 = FUN_005008a0(this,(this->field97_0x64 >> 0xc & 0xf) + 1,param_3);
        return (uint)(iVar1 != 0);
      }
      break;
    case 6:
      n = this->field97_0x64;
      value = FUN_004ff860(&this->field0_0x0);
      if (value != (n >> 0x10 & 0xf)) {
        iVar1 = FUN_00500940(this,(this->field97_0x64 >> 0x10 & 0xf) + 1,param_3);
        return (uint)(iVar1 != 0);
      }
      n = this->field97_0x64;
      value = FUN_004ff870(&this->field0_0x0);
      if (value != (n >> 0x14 & 0xf)) {
        iVar1 = FUN_005009e0(this,(this->field97_0x64 >> 0x14 & 0xf) + 1,param_3);
        return (uint)(iVar1 != 0);
      }
      break;
    case 7:
      iVar1 = (**(code **)(this->field0_0x0 + 0xac))(param_2,param_3);
      uVar3 = (uint)(iVar1 != 0);
    }
  }
  return uVar3;
}
```

