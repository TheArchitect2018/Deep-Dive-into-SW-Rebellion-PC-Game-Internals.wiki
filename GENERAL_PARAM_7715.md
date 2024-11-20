### summary
unknown

### values
game_type |   side      | difficulty | value
| :---:   |   :---:     | :---:      | :---:
| 0       |    -        |   -        | 5
| 1       | alliance    | easy       | 5
| 2       | alliance    | medium     | 5
| 3       | alliance    | hard       | 5
| 4       | empire      | easy       | 5
| 5       | empire      | medium     | 5
| 6       | empire      | hard       | 5
| 7       | multiplayer |   -        | 5

### usage
```c++
uint sub_558590(int *param_1, uint param_2)
{
  uint uVar1;
  int iVar2;
  uint uVar3;
  int iVar4;
  int iVar5;
  
  uVar1 = param_2;
  // std::max(*param_1, param_2);
  iVar2 = sub_53c890(*param_1, param_2);
  iVar4 = 0;
  iVar5 = 0;
  param_2 = 0;

  if (0 < iVar2) {

    do {
      
      if (param_2 < *param_1) {
        
        int value = (((uVar1 - iVar4) - iVar5) + *param_1) * GENERAL_PARAM_7715;
        
        uVar3 = sub_53ca50(value); // get_random(99) < value
        if (uVar3 != 0) {
          iVar4++;
        }
      }

      if (param_2 < uVar1) {

        int value = (((*param_1 - iVar4) - iVar5) + uVar1) * GENERAL_PARAM_7715;

        uVar3 = sub_53ca50(value); // get_random(99) < value
        if (uVar3 != 0) {
          iVar5++;
        }
      }

      param_2++;
    } 
    while (param_2 < iVar2);
  }

  if ((iVar4 == 0) && (iVar5 == 0)) {

    if (*param_1 == 0) {
      if (uVar1 != 0) {
        iVar5 = 1;
      }
    }
    else {
      iVar4 = 1;
    }
  }

  *param_1 = *param_1 - iVar4;
  iVar5 = uVar1 - iVar5;
  uVar1 = iVar5;
  
  if (iVar5 < *param_1) {
    *param_1 = iVar5;
  }

  return 1;
}
```
