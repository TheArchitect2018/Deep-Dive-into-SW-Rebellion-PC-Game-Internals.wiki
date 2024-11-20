### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 9
| 1         | alliance    | easy       | 9
| 2         | alliance    | medium     | 9
| 3         | alliance    | hard       | 9
| 4         | empire      | easy       | 9
| 5         | empire      | medium     | 9
| 6         | empire      | hard       | 9
| 7         | multiplayer |    -       | 9

### usage
```c++
int sub_55b2e0(int param_1, int param_2)
{
  int iVar1;
  
  iVar1 = 0;

  if (param_1 == param_2) {
    iVar1 = get_random(GENERAL_PARAM_6188);  // 19
    return iVar1 + GENERAL_PARAM_6187;       // 1
  }
  if (param_2 == 3) {
    iVar1 = get_random(GENERAL_PARAM_6190);  // 9
    iVar1 = iVar1 + GENERAL_PARAM_6189;      // 1
  }
  return iVar1;
}
```