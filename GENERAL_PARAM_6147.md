### summary
unknown, max value allowed is 16383

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 100
| 1         | alliance    | easy       | 100
| 2         | alliance    | medium     | 100
| 3         | alliance    | hard       | 100
| 4         | empire      | easy       | 100
| 5         | empire      | medium     | 100
| 6         | empire      | hard       | 100
| 7         | multiplayer |    -       | 100

### usage
```c++
uint __thiscall sub_548510(void *this, void *param_1, void *param_2)
{
  void *this_00;
  uint uVar1;
  int iVar2;
  bool bVar3;
  unknown_struct local_28;
  uint local_c [3];
  
  uVar1 = sub_4f8330(this, param_1, param_2);
  bVar3 = uVar1 != 0;
  if ((this->field33_0x24 & 0x30) == 0) {
    iVar2 = sub_54b320(this);
    if ((iVar2 == 0) || (!bVar3)) {
      bVar3 = false;
    }
    else {
      bVar3 = true;
    }
  }

  this_00 = &this->field80_0x5c;

  sub_53e9a0(this_00, GENERAL_PARAM_6146); // 300 (max 32767)
  sub_53e9e0(this_00, GENERAL_PARAM_6147); // 100 (max 16383)
  
  sub_4fc5c0(&local_28);
  copy_fields_4to9(&local_28, param_2);
  local_28.field8_0x14 = sub_4fc4b0();

  uVar1 = sub_53e1c0(0x392, 1, this, this_00, &local_28);

  if ((uVar1 == 0) || (!bVar3)) {
    bVar3 = false;
  }
  else {
    bVar3 = true;
  }

  sub_53e9a0(&this->field81_0x64, GENERAL_PARAM_6148); // 300 (max 32767)
  sub_53e9e0(&this->field81_0x64, GENERAL_PARAM_6149); // 300 (max 16383)

  copy_fields_4to9(&local_28, param_2);
  local_28.field8_0x14 = sub_4fc4b0();
  iVar2 = sub_542770(this,1, &local_28);
  
  if ((iVar2 == 0) || (!bVar3)) {
    uVar1 = 0;
  }
  else {
    uVar1 = 1;
  }
  
  sub_4fc690(&local_28);
  return uVar1;
}

int sub_53e9a0(AutoClass73 *this, int param_1)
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

int sub_53e9e0(void *this, int param_1)
{
  uint uVar1;
  
  if (16383 < param_1) {
    param_1 = 16383;
  }
  
  if ((this->field1_0x4 >> 1 & 0x7fff) != param_1) {
    uVar1 = param_1 & 0x7fff;
    param_1 = this->field0_0x0 + 1;
    this->field1_0x4 = this->field1_0x4 & 0xffff0001 | uVar1 << 1;
    this->field0_0x0 = param_1;
  }
  return param_1;
}
```
