### summary
unknown, random

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 99
| 1         | alliance    | easy       | 99
| 2         | alliance    | medium     | 99
| 3         | alliance    | hard       | 99
| 4         | empire      | easy       | 99
| 5         | empire      | medium     | 99
| 6         | empire      | hard       | 99
| 7         | multiplayer |    -       | 99

### usage
```c++
uint sub_55cfe0(int *output)
{
  int value;
  
  value = get_random(GENERAL_PARAM_3080);
  *output = value + GENERAL_PARAM_3079;
  return 1;
}
```