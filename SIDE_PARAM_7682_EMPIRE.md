### summary
core system seeding

### values
| game_type |   side      | difficulty | alliance | EMPIRE
| :---:     |   :---:     | :---:      | :---:    | :---:
| 0         |    -        |    -       | 60       | 60
| 1         | alliance    | easy       | 60       | 60
| 2         | alliance    | medium     | 60       | 60
| 3         | alliance    | hard       | 60       | 60
| 4         | empire      | easy       | 60       | 60
| 5         | empire      | medium     | 60       | 60
| 6         | empire      | hard       | 60       | 60
| 7         | multiplayer |    -       | 60       | 60

### usage
```c++
int sub_557e80(int side, int support)
{
  int value = 0;
 
  if (side == SIDE_ALLIANCE) {

    if (support == 0) {
      value = get_random(SIDE_PARAM_7683_ALLIANCE);
      return value + SIDE_PARAM_7682_ALLIANCE;
    }

    value = get_random(SIDE_PARAM_7685_ALLIANCE);
    return value + SIDE_PARAM_7684_ALLIANCE;
  }
  else if (side == SIDE_EMPIRE) {

    if (support == 0) {
      value = get_random(SIDE_PARAM_7683_EMPIRE);
      return 100 - (value + SIDE_PARAM_7682_EMPIRE);
    }

    value = get_random(SIDE_PARAM_7685_EMPIRE);
    return 100 - (value + SIDE_PARAM_7684_EMPIRE);
  }
  else if (side == SIDE_NEUTRAL) {

    value = get_random(GENERAL_PARAM_7764);
    return value + (50 - GENERAL_PARAM_7764 / 2);
  }

  return value;
}
```