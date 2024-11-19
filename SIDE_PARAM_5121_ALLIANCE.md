### summary
used in seeding extra personnel (beyond the hardcoded values). medium galaxy

### values
| game_type |   side      | difficulty | ALLIANCE | empire
| :---:     |   :---:     | :---:      | :---:    | :---:
| 0         |    -        |    -       | 2        | 2
| 1         | alliance    | easy       | 2        | 2
| 2         | alliance    | medium     | 2        | 2
| 3         | alliance    | hard       | 2        | 2
| 4         | empire      | easy       | 2        | 2
| 5         | empire      | medium     | 2        | 2
| 6         | empire      | hard       | 2        | 2
| 7         | multiplayer |    -       | 2        | 2

### usage
```c++
uint sub_55bfa0(int side, int galaxy_size, int *value)
{
  *value = 0;
  
  if (side == 1) {

    if (galaxy_size == 1) {
      *value = SIDE_PARAM_5120_ALLIANCE;  // small galaxy
      return 1;
    }
    if (galaxy_size == 2) {
      *value = SIDE_PARAM_5121_ALLIANCE;  // medium galaxy
      return 1;
    }
    if (galaxy_size == 3) {
      *value = SIDE_PARAM_5122_ALLIANCE;  // large galaxy
      return 1;
    }
  }
  else if (side == 2) {

    if (galaxy_size == 1) {
      *value = SIDE_PARAM_5120_EMPIRE;  // small galaxy
      return galaxy_size;
    }
    if (galaxy_size == 2) {
      *value = SIDE_PARAM_5121_EMPIRE;  // medium galaxy
      return 1;
    }
    if (galaxy_size == 3) {
      *value = SIDE_PARAM_5122_EMPIRE;  // large galaxy
    }
  }
  return 1;
}
```