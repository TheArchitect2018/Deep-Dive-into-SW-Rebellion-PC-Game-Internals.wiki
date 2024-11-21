### summary
used in rim system calculation, excludes Yavin, need more context

### values
game_type |   side      | difficulty | value
| :---:   |   :---:     | :---:      | :---:
| 0       |    -        |   -        | 0
| 1       | alliance    | easy       | 0
| 2       | alliance    | medium     | 0
| 3       | alliance    | hard       | 0
| 4       | empire      | easy       | 0
| 5       | empire      | medium     | 0
| 6       | empire      | hard       | 0
| 7       | multiplayer |   -        | 0

### usage
```c++
int sub_5581a0(void)
{
  int value;
  
  value = get_random(GENERAL_PARAM_7765);
  return value + (50 - GENERAL_PARAM_7765 / 2);
}
```