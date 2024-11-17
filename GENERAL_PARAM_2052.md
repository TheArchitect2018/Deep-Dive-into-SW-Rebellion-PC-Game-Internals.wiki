### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 2
| 1         | alliance    | easy       | 2
| 2         | alliance    | medium     | 2
| 3         | alliance    | hard       | 2
| 4         | empire      | easy       | 2
| 5         | empire      | medium     | 2
| 6         | empire      | hard       | 2
| 7         | multiplayer |    -       | 2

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
