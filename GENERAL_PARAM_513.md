### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 30
| 1         | alliance    |  easy      | 30
| 2         | alliance    | medium     | 30
| 3         | alliance    | hard       | 30
| 4         | empire      | easy       | 30
| 5         | empire      | medium     | 30
| 6         | empire      | hard       | 30
| 7         | multiplayer |   -        | 30


### usage

```c++
uint sub_55d2d0(int param_1, int param_2, int param_3, int param_4, uint *param_5, uint *param_6)
{
  int iVar1;
  int iVar2;
  int iVar3;
  
  *param_5 = 0;
  *param_6 = 0;

  iVar1 = param_2 / GENERAL_PARAM_513;
  iVar2 = param_4 / GENERAL_PARAM_513;
  iVar3 = get_random(GENERAL_PARAM_514);
  iVar3 = iVar3 + ((iVar1 + param_1) - (iVar2 + param_3));
  *param_5 = iVar3 <= GENERAL_PARAM_515;
  *param_6 = GENERAL_PARAM_516 <= iVar3;
  return 1;
}
```