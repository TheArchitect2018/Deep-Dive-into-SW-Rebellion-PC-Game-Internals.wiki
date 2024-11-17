### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 20
| 1         | alliance    | easy       | 20
| 2         | alliance    | medium     | 20
| 3         | alliance    | hard       | 20
| 4         | empire      | easy       | 20
| 5         | empire      | medium     | 20
| 6         | empire      | hard       | 20
| 7         | multiplayer |    -       | 20

### usage
```c++
int sub_55ca80(int param_1, int *param_2, int param_3, int param_4, uint *param_5)
{
  int iVar1;
  uint value;
  int iVar2;
  
  *param_5 = 0;
  iVar1 = sub_40ef30();  // just returns 1
  if (iVar1 != 0) {
    value = sub_53c8f0(*param_2, GENERAL_PARAM_4096);  // calculate percentage 
    if (value == 0) {
      value = 1;
    }
    iVar2 = ceiling_divide(param_2[1],value);
    *param_5 = iVar2 + param_1;
    value = sub_53c8f0(iVar2 + param_1, param_3);  // calculate percentage 
    *param_5 = value;
    if (param_4 == 0) {
      iVar2 = get_random(value);
      *param_5 = iVar2 + *param_5 / 2;
    }
  }
  return iVar1;
}
```