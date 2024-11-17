unknown

### values

| game_type |   x   | easy | medium | hard | multiplayer
| ---:      |:---:  |:---:  |:---:  |:---: |:---:
| alliance  | 5     | 5    | 5      | 5    | 5
| empire    | 5     | 5    | 5      | 5    | 5

### usage

```c++
uint get_param_512(int param_1, uint *param_2)
{
  uint uVar1;
  
  *param_2 = 0;
  uVar1 = check_probability_success(param_1 / GENERAL_PARAM_512);
  *param_2 = uVar1;
  return 1;
}
```


