### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 1
| 1         | alliance    | easy       | 1
| 2         | alliance    | medium     | 1
| 3         | alliance    | hard       | 1
| 4         | empire      | easy       | 1
| 5         | empire      | medium     | 1
| 6         | empire      | hard       | 1
| 7         | multiplayer |    -       | 1

### usage
```c++
uint sub_55b110(int param_1, int param_2, int param_3, int *param_4, int *param_5, int *param_6)
{
  int iVar1;
  int iVar2;
  
  *param_4 = 0;
  *param_5 = 0;
  *param_6 = 0;

  if (param_1 == 0) {
    return 1;
  }

  if (param_3 == 0) {

    if (param_2 == 0) {

      iVar2 = get_random(GENERAL_PARAM_6177); // 0
      *param_4 = iVar2 + GENERAL_PARAM_6176;  // 1

      *param_5 = 1;
      *param_6 = 0;
      return 1;
    }

    iVar1 = get_random(GENERAL_PARAM_6179); // 4
    iVar2 = GENERAL_PARAM_6178;             // 1
  }
  else {

    iVar1 = get_random(GENERAL_PARAM_6181); // 4
    iVar2 = GENERAL_PARAM_6180;             // 1
  }

  *param_4 = iVar1 + iVar2;
  *param_5 = 1;
  *param_6 = 1;

  return 1;
}
```