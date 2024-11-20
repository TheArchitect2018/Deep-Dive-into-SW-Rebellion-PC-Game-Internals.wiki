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