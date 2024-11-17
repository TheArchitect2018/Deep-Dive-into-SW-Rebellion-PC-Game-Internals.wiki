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
uint sub_4ee4a0(void *this, void *param_1)
{
  uint uVar1;
  int iVar2;
  
  uVar1 = (uint)(this->field145_0x94 != 0);
  if (uVar1 != 0) {
    iVar2 = GENERAL_PARAM_2563;
    if ((this->field168_0xac & 4) == 0) {
      iVar2 = GENERAL_PARAM_2564;
    }
    uVar1 = FUN_0053c880(this->field145_0x94 - iVar2);
    uVar1 = FUN_004ed670(this, uVar1, param_1);
  }
  return uVar1;
}
```