### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | -5
| 1         | alliance    | easy       | -5
| 2         | alliance    | medium     | -5
| 3         | alliance    | hard       | -5
| 4         | empire      | easy       | -5
| 5         | empire      | medium     | -5
| 6         | empire      | hard       | -5
| 7         | multiplayer |    -       | -5

### usage
```c++
int sub_53d460(void)
{
  int random;
  
  random = get_random(GENERAL_PARAM_2592);
  return random + GENERAL_PARAM_2593;
}

uint sub_55ff50(uint param_1, int param_2, void *param_3)
{
  uint uVar1;
  int iVar2;
  
  uVar1 = 1;
  if (param_2 == 0) {
    iVar2 = sub_53d460();
    uVar1 = sub_5600e0(iVar2, 1, param_3); // retrieve mjchar/mnchar
    uVar1 = (uVar1 != 0);
  }
  return uVar1;
}
```