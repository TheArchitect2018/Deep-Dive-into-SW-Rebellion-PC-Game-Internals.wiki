### summary
unknown

### values
game_type |   side      | difficulty | value
| :---:   |   :---:     | :---:      | :---:
| 0       |    -        |   -        | 5
| 1       | alliance    | easy       | 5
| 2       | alliance    | medium     | 5
| 3       | alliance    | hard       | 5
| 4       | empire      | easy       | 5
| 5       | empire      | medium     | 5
| 6       | empire      | hard       | 5
| 7       | multiplayer |   -        | 5

### usage
```c++
int sub_558870(int param_1)
{
  int iVar1;
  
  iVar1 = GENERAL_PARAM_7706;    // 5
  if (param_1 == 0) {
    iVar1 = -GENERAL_PARAM_7706; // -5
  }
  return iVar1;
}
```