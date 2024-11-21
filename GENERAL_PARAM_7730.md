### summary
galaxy seeding, percent of core systems to populate, random

### values
game_type |   side      | difficulty | value
| :---:   |   :---:     | :---:      | :---:
| 0       |    -        |   -        | 100
| 1       | alliance    | easy       | 100
| 2       | alliance    | medium     | 100
| 3       | alliance    | hard       | 100
| 4       | empire      | easy       | 100
| 5       | empire      | medium     | 100
| 6       | empire      | hard       | 100
| 7       | multiplayer |   -        | 100

### usage
```c++
int sub_557e70(void)
{
  uint uVar1;
  
  uVar1 = sub_53ca50(GENERAL_PARAM_7730); // get_random(99) < GENERAL_PARAM_7730
  return uVar1;
}
```