### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 25
| 1         | alliance    | easy       | 25
| 2         | alliance    | medium     | 25
| 3         | alliance    | hard       | 25
| 4         | empire      | easy       | 25
| 5         | empire      | medium     | 25
| 6         | empire      | hard       | 25
| 7         | multiplayer |    -       | 25

### usage
```c++
uint get_param_2577(uint *param_1)
{
  uint uVar1;
  
  uVar1 = check_probability_success(GENERAL_PARAM_2577); // sub_53ca50: get_random(99) < GENERAL_PARAM_2577
  *param_1 = uVar1;
  return 1;
}
```