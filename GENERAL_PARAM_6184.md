### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 19
| 1         | alliance    | easy       | 19
| 2         | alliance    | medium     | 19
| 3         | alliance    | hard       | 19
| 4         | empire      | easy       | 19
| 5         | empire      | medium     | 19
| 6         | empire      | hard       | 19
| 7         | multiplayer |    -       | 19

### usage
```c++
int sub_55b290(int param_1, int param_2)
{
  int iVar1;
  
  iVar1 = 0;

  if (param_1 == param_2) {
    iVar1 = get_random(GENERAL_PARAM_6184);  // 19
    return iVar1 + GENERAL_PARAM_6183;       // 1
  }
  if (param_2 == 3) {
    iVar1 = get_random(GENERAL_PARAM_6186);  // 9
    iVar1 = iVar1 + GENERAL_PARAM_6185;      // 1
  }
  return iVar1;
}
```