### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 30
| 1         | alliance    | easy       | 30
| 2         | alliance    | medium     | 30
| 3         | alliance    | hard       | 30
| 4         | empire      | easy       | 30
| 5         | empire      | medium     | 30
| 6         | empire      | hard       | 30
| 7         | multiplayer |    -       | 30

### usage
```c++
uint sub_500260(void *param_1)
{
  uint uVar1;
  
  uVar1 = GENERAL_PARAM_2052;
  if ((param_1->field92_0x5c & 2) == 0) {
    uVar1 = GENERAL_PARAM_2053;
  }
  return uVar1;
}
```
