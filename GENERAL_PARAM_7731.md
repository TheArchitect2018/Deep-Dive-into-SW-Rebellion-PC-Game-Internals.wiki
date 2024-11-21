### summary
galaxy seeding, percent of rim systems to populate

### values
game_type |   side      | difficulty | value
| :---:   |   :---:     | :---:      | :---:
| 0       |    -        |   -        | 31
| 1       | alliance    | easy       | 31
| 2       | alliance    | medium     | 31
| 3       | alliance    | hard       | 31
| 4       | empire      | easy       | 31
| 5       | empire      | medium     | 31
| 6       | empire      | hard       | 31
| 7       | multiplayer |   -        | 31

### usage
```c++
int sub_558190(void)
{
  uint uVar1;
  
  uVar1 = sub_53ca50(GENERAL_PARAM_7731); // get_random(99) < GENERAL_PARAM_7731
  return uVar1;
}
```