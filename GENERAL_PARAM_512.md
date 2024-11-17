### summary
unknown

### values
game_type |   side      | difficulty | value
| :---:   |   :---:     | :---:      | :---:
| 0       |    -        |    -       | 100
| 1       | alliance    |  easy      | 100
| 2       | alliance    | medium     | 100
| 3       | alliance    | hard       | 100
| 4       | empire      | easy       | 100
| 5       | empire      | medium     | 100
| 6       | empire      | hard       | 100
| 7       | multiplayer |   -        | 100

### usage

```c++
uint sub_55d2a0(int param_1, uint *param_2)
{
  uint uVar1;
  
  *param_2 = 0;
  uVar1 = check_probability_success(param_1 / GENERAL_PARAM_512);
  *param_2 = uVar1;
  return 1;
}
```


