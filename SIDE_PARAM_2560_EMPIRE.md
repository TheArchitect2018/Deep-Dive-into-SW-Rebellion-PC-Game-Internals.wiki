### summary
unknown

### values
| game_type |   side      | difficulty | alliance | EMPIRE
| :---:     |   :---:     | :---:      | :---:    | :---:
| 0         |    -        |    -       | 50       | 50
| 1         | alliance    | easy       | 50       | 50
| 2         | alliance    | medium     | 50       | 50
| 3         | alliance    | hard       | 50       | 50
| 4         | empire      | easy       | 50       | 50
| 5         | empire      | medium     | 50       | 50
| 6         | empire      | hard       | 50       | 50
| 7         | multiplayer |    -       | 50       | 50

### usage
```c++
int sub_53d370(int side, int param_2, int param_3)
{
  int iVar1;
  int iVar2;
  int iVar3;
  bool valid;
  
  iVar3 = 0;
  if ((side < 1) || (3 < side)) {
    valid = false;
  }
  else {
    valid = true;
  }
  if ((valid) && (side != 3)) {
    iVar3 = param_3;
    iVar1 = param_2;
    iVar2 = SIDE_PARAM_2560_ALLIANCE;
    if ((side != 1) && (iVar1 = param_3, iVar2 = param_3, side == 2)) {
      iVar3 = param_2;
      iVar2 = SIDE_PARAM_2560_EMPIRE;
    }
    iVar3 = (iVar3 - iVar1) / iVar2 + iVar3 / iVar2;
  }
  return iVar3;
}
```