### summary
unknown, extra value

### values
| game_type |   side      | difficulty | ALLIANCE | empire
| :---:     |   :---:     | :---:      | :---:    | :---:
| 0         |    -        |    -       | 0        | 0
| 1         | alliance    | easy       | 0        | 0
| 2         | alliance    | medium     | 0        | 0
| 3         | alliance    | hard       | 0        | 0
| 4         | empire      | easy       | 0        | 0
| 5         | empire      | medium     | 0        | 0
| 6         | empire      | hard       | 0        | 0
| 7         | multiplayer |    -       | 0        | 0

### usage
```c++
int sub_53d3f0(int side, int param_2)
{
  int value;
  bool valid;
  
  value = 0;
  if ((side < 1) || (3 < side)) {
    valid = false;
  }
  else {
    valid = true;
  }
  if (((valid) && (side != 3)) && (param_2 != 0)) {
    if (side == ALLIANCE) { // 1
      value = get_random(SIDE_PARAM_2561_ALLIANCE);
      return value + SIDE_PARAM_2562_ALLIANCE;
    }
    if (side == EMPIRE) { // 2
      value = get_random(SIDE_PARAM_2561_EMPIRE);
      value = value + SIDE_PARAM_2562_EMPIRE;
    }
  }
  return value;
}
```