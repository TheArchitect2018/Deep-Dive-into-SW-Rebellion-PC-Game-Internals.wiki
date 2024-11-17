### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 60
| 1         | alliance    | easy       | 60
| 2         | alliance    | medium     | 60
| 3         | alliance    | hard       | 60
| 4         | empire      | easy       | 60
| 5         | empire      | medium     | 60
| 6         | empire      | hard       | 60
| 7         | multiplayer |    -       | 60

### usage
```c++
uint sub_56df00(void *this, void *param_1)
{
  int iVar1;
  uint uVar2;
  
  iVar1 = 1;
  if (((this->field172_0xb0 & 1) == 0) || (this->field137_0x8c < GENERAL_PARAM_3078)) {
    iVar1 = 0;
  }
  uVar2 = sub_56de20(this, iVar1, param_1);
  return uVar2;
}
```