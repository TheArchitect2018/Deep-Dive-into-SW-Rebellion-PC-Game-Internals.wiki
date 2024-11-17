### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 100
| 1         | alliance    | easy       | 100
| 2         | alliance    | medium     | 100
| 3         | alliance    | hard       | 100
| 4         | empire      | easy       | 100
| 5         | empire      | medium     | 100
| 6         | empire      | hard       | 100
| 7         | multiplayer |    -       | 100

### usage
```c++
uint __cdecl sub_53d240(int *param_1)
{
  uint uVar1;
  int random1;
  int random2;
  
  *param_1 = 0;
  random1 = GENERAL_PARAM_2574;
  uVar1 = check_probability_success(GENERAL_PARAM_2574); // sub_53ca50: get_random(99) < GENERAL_PARAM_2574
  random2 = GENERAL_PARAM_2576;
  if (uVar1 != 0) {
    random1 = get_random(random1);
    random2 = get_random(random2);
    *param_1 = random2 + random1 + GENERAL_PARAM_2575;
  }
  return 1;
}
```