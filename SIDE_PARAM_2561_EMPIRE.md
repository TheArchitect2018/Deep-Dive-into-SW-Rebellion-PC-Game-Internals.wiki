### summary
unknown, random value

### values
| game_type |   side      | difficulty | alliance | EMPIRE
| :---:     |   :---:     | :---:      | :---:    | :---:
| 0         |    -        |    -       | 5        | 5
| 1         | alliance    | easy       | 5        | 5
| 2         | alliance    | medium     | 5        | 5
| 3         | alliance    | hard       | 5        | 5
| 4         | empire      | easy       | 5        | 5
| 5         | empire      | medium     | 5        | 5
| 6         | empire      | hard       | 5        | 5
| 7         | multiplayer |    -       | 5        | 5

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