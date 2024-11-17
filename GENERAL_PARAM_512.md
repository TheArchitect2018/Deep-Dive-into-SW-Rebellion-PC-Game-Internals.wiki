### summary
unknown

### values
game_type |   side      | difficulty | value
| :---:   |   :---:     | :---:      | :---:
| 0       |    -        |    -       | 5
| 1       | alliance    |  easy      | 5
| 2       | alliance    | medium     | 5
| 3       | alliance    | hard       | 5
| 4       | empire      | easy       | 5
| 5       | empire      | medium     | 5
| 6       | empire      | hard       | 5
| 7       | multiplayer |   -        | 5

### usage

```c++
uint sub_55d2a0(int param_1, uint *param_2)
{
  uint uVar1;
  
  *param_2 = 0;
  uVar1 = sub_53ca50(param_1 / GENERAL_PARAM_512); // get_random(99) < (param_1 / GENERAL_PARAM_512)
  *param_2 = uVar1;
  return 1;
}
```


