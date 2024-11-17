### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 2
| 1         | alliance    | easy       | 2
| 2         | alliance    | medium     | 2
| 3         | alliance    | hard       | 2
| 4         | empire      | easy       | 2
| 5         | empire      | medium     | 2
| 6         | empire      | hard       | 2
| 7         | multiplayer |    -       | 2

### usage
```c++
uint sub_4ee4a0(void *this, void *param_1)
{
  uint uVar1;
  int iVar2;
  
  uVar1 = (this->field145_0x94 != 0);
  if (uVar1 != 0) {
    iVar2 = GENERAL_PARAM_2563;
    if ((this->field168_0xac & 4) == 0) {
      iVar2 = GENERAL_PARAM_2564;
    }
    uVar1 = sub_53c880(this->field145_0x94 - iVar2);
    uVar1 = sub_4ed670(this, uVar1, param_1);
  }
  return uVar1;
}
```
