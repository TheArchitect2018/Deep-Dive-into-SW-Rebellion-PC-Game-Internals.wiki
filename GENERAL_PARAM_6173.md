### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 50
| 1         | alliance    | easy       | 50
| 2         | alliance    | medium     | 50
| 3         | alliance    | hard       | 50
| 4         | empire      | easy       | 50
| 5         | empire      | medium     | 50
| 6         | empire      | hard       | 50
| 7         | multiplayer |    -       | 50

### usage
```c++
uint sub_55b1f0(int param_1, int param_2, int *result)
{
  uint percent;
  int random;
  
  *param_3 = param_1;
  if (param_1 < param_2) {
    
    // percent = (GENERAL_PARAM_6173 * (param_2 - param_1)) / 100
    percent = sub_53c8f0(param_2 - param_1, GENERAL_PARAM_6173);
    
    random = get_random(percent);
    *result = *result + random;
  }
  return 1;
}
```