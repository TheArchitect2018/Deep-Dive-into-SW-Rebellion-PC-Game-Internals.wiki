### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 40
| 1         | alliance    |  easy      | 40
| 2         | alliance    | medium     | 40
| 3         | alliance    | hard       | 40
| 4         | empire      | easy       | 40
| 5         | empire      | medium     | 40
| 6         | empire      | hard       | 40
| 7         | multiplayer |   -        | 40

### usage
```c++
uint sub_55d120(int param_1, int param_2, int *param_3)
{
  *param_3 = (param_2 / GENERAL_PARAM_1537 + 1) * param_1;
  return 1;
}
```