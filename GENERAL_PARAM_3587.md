### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | -100
| 1         | alliance    | easy       | -100
| 2         | alliance    | medium     | -100
| 3         | alliance    | hard       | -100
| 4         | empire      | easy       | -100
| 5         | empire      | medium     | -100
| 6         | empire      | hard       | -100
| 7         | multiplayer |    -       | -100

### usage
```c++
uint sub_55cca0(uint param_1, int param_2, int param_3, int *param_4, int *param_5)
{
  uint uVar1;
  
  *param_4 = 0;
  *param_5 = 0;
  if ((param_2 != 0) && (param_3 != 0)) {
    *param_5 = param_3 + param_2 + GENERAL_PARAM_3587;
  }
  if (0 < *param_5) {
    uVar1 = check_probability_success(*param_5); // sub_53ca50: get_random(99) < *param_5 
    *param_4 = uVar1;
  }
  return 1;
}
```