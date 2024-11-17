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
uint sub_55d1b0(undefined4 *param_1)
{
  uint uVar1;
  
  uVar1 = sub_53ca50(GENERAL_PARAM_1542); // get_random(99) < GENERAL_PARAM_1542
  *param_1 = uVar1;
  return 1;
}
```