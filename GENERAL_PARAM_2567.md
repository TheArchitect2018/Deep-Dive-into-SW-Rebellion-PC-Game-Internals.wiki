### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 29
| 1         | alliance    | easy       | 29
| 2         | alliance    | medium     | 29
| 3         | alliance    | hard       | 29
| 4         | empire      | easy       | 29
| 5         | empire      | medium     | 29
| 6         | empire      | hard       | 29
| 7         | multiplayer |    -       | 29

### usage
```c++
uint sub_53d0f0(int param_1, int *param_2)
{
  uint uVar1;
  int random1;
  int random2;
  
  *param_2 = 0;
  random1 = max_value(GENERAL_PARAM_2565, 100 - param_1);
  uVar1 = check_probability_success(random1); // sub_53ca50: get_random(99) < random1
  random2 = GENERAL_PARAM_2567;
  if (uVar1 != 0) {
    random1 = get_random(random1);
    random2 = get_random(random2);
    *param_2 = random2 + random1 + GENERAL_PARAM_2566;
  }
  return 1;
}
```