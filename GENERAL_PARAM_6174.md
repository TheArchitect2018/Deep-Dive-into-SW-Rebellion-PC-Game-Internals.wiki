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
uint sub_55b230(int param_1, int *result)
{
  uint percent;

  // percent = (GENERAL_PARAM_6174 * param_1) / 100
  percent = sub_0053c8f0(param_1, GENERAL_PARAM_6174);

  *result = percent + param_1;
  return 1;
}
```