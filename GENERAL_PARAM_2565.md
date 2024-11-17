### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 1
| 1         | alliance    | easy       | 1
| 2         | alliance    | medium     | 1
| 3         | alliance    | hard       | 1
| 4         | empire      | easy       | 1
| 5         | empire      | medium     | 1
| 6         | empire      | hard       | 1
| 7         | multiplayer |    -       | 1

### usage
```c++
uint sub_53d0f0(int param_1, int *param_2)
{
  uint uVar1;
  int random1;
  int random2;
  
  *param_2 = 0;
  random1 = max_value(GENERAL_PARAM_2565, 100 - param_1);
  uVar1 = check_probability_success(random1); // sub_53ca50: get_random(1 + 99) < random1
  random2 = GENERAL_PARAM_2567;
  if (uVar1 != 0) {
    random1 = get_random(1 + random1);
    random2 = get_random(1 + random2);
    *param_2 = random2 + random1 + GENERAL_PARAM_2566;
  }
  return 1;
}
```