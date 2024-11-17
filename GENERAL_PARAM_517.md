### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 8
| 1         | alliance    |  easy      | 8
| 2         | alliance    | medium     | 8
| 3         | alliance    | hard       | 8
| 4         | empire      | easy       | 8
| 5         | empire      | medium     | 8
| 6         | empire      | hard       | 8
| 7         | multiplayer |   -        | 8

### usage
```c++
uint sub_55d350(int param_1, int *param_2)
{
  uint uVar1;
  
  *param_2 = 0;
  if (0 < param_1) {
    do {
    
      uVar1 = sub_53ca50(GENERAL_PARAM_517); // get_random(99) < GENERAL_PARAM_517
      param_1--;
      *param_2 = *param_2 + (uVar1 != 0);
    
    } while (param_1 != 0);
  }
  return 1;
}
```