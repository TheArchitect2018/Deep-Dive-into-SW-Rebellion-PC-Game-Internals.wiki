### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 50
| 1         | alliance    | easy       | 50
| 2         | alliance    | medium     | 50
| 3         | alliance    | hard       | 50
| 4         | empire      | easy       | 50
| 5         | empire      | medium     | 50
| 6         | empire      | hard       | 50
| 7         | multiplayer |    -       | 50

### usage
```c++
uint sub_5600a0(void *this, void *param_1, void *param_2)
{
  int iVar1;
  int iVar2;
  
  iVar2 = 0;
  if ((this->field88_0x58 & 1) != 0) {
    iVar1 = sub_4ed020(param_1);
    if (iVar1 == 2) {
      iVar2 = GENERAL_PARAM_3076;
    }
  }
  iVar2 = FUN_004ed5f0(param_1, iVar2, param_2);
  return (iVar2 != 0);
}
```