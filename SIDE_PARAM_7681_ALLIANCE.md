### summary
core system seeding

### values
| game_type |   side      | difficulty | ALLIANCE | empire
| :---:     |   :---:     | :---:      | :---:    | :---:
| 0         |    -        |    -       | 0        | 10
| 1         | alliance    | easy       | 0        | 4
| 2         | alliance    | medium     | 0        | 10
| 3         | alliance    | hard       | 0        | 10
| 4         | empire      | easy       | 0        | 4
| 5         | empire      | medium     | 0        | 10
| 6         | empire      | hard       | 0        | 5
| 7         | multiplayer |    -       | 0        | 4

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