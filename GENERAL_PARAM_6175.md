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
uint sub_55b260(int param_1, int param_2, int *param_3)
{
  uint percent;

  // percent = ((param_2 / GENERAL_PARAM_6175) * param_1) / 100  
  percent = calculate_value(param_1, param_2 / GENERAL_PARAM_6175);

  *param_3 = percent + param_1;
  return 1;
}
```