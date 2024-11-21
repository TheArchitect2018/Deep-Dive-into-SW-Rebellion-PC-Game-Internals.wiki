### summary
core system seeding

### values
| game_type |   side      | difficulty | ALLIANCE | empire
| :---:     |   :---:     | :---:      | :---:    | :---:
| 0         |    -        |    -       | 20       | 25
| 1         | alliance    | easy       | 10       | 10
| 2         | alliance    | medium     | 20       | 25
| 3         | alliance    | hard       | 15       | 30
| 4         | empire      | easy       | 10       | 10
| 5         | empire      | medium     | 35       | 10
| 6         | empire      | hard       | 40       | 10
| 7         | multiplayer |    -       | 10       | 10

### usage
```c++
int sub_557f60(int side, int support)
{
  if (side == ALLIANCE) {

    if (support == 0) {
      return SIDE_PARAM_7680_ALLIANCE;
    }
    return SIDE_PARAM_7681_ALLIANCE;
  }

  if (side == EMPIRE) {

    if (support == 0) {
      return SIDE_PARAM_7680_EMPIRE;
    }
    return SIDE_PARAM_7681_EMPIRE;
  }

  if (side != NEUTRAL) {
    return support;
  }

  if (support == 0) {
    return (((100 - SIDE_PARAM_7680_ALLIANCE) - SIDE_PARAM_7680_EMPIRE) - SIDE_PARAM_7681_ALLIANCE) - SIDE_PARAM_7681_EMPIRE;
  }
  return 0;
}
```
used in seeding:
```c++
int sub_518f00(void *this)
{
  // code removed

    alliance_strong_support = sub_557f60(SIDE_ALLIANCE, 0);
    empire_strong_support = sub_557f60(SIDE_EMPIRE, 0);

    alliance_weak_support = sub_557f60(SIDE_ALLIANCE, 1);
    empire_weak_support = sub_557f60(SIDE_EMPIRE, 1);

  // code removed
}
```