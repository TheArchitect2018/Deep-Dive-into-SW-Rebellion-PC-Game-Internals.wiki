### summary
unknown, max value

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 10
| 1         | alliance    | easy       | 10
| 2         | alliance    | medium     | 10
| 3         | alliance    | hard       | 10
| 4         | empire      | easy       | 10
| 5         | empire      | medium     | 10
| 6         | empire      | hard       | 10
| 7         | multiplayer |    -       | 10

### usage
```c++
int sub_53ca20(int min_value, int max_value)
{
  int random_value;
  
  random_value = get_random(max_value - min_value);
  return random_value + min_value;
}

int sub_55d140(int param_1, uint *param_2)
{
  int iVar1;
  
  iVar1 = sub_53ca20(GENERAL_PARAM_1538, GENERAL_PARAM_1539);
  *param_2 = (param_1 < iVar1);
  return 1;
}
```