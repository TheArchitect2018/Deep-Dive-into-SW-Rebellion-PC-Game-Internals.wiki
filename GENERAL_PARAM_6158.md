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
int sub_56b540(void *this, int param_1, int param_2, int *param_3, void *param_4)
{
  bool bVar1;
  void *this_00;
  void *pvVar2;
  int iVar3;
  int iVar4;
  uint uVar5;
  int local_c;
  int local_10;
  int local_8;
  int local_4;
  
  *param_3 = 0;
  local_10 = 0;
  iVar3 = sub_584d30(this, &local_10);
  param_3 = NULL;

  iVar4 = sub_56a870(this, &param_3);
  if ((iVar4 == 0) || (iVar3 == 0)) {
    iVar3 = 0;
  }
  else {
    iVar3 = 1;
  }

  if (local_10 != 0) {
    local_c = 0;
    iVar4 = sub_531ff0(param_1, param_3, &local_c);
    if ((iVar4 == 0) || (iVar3 == 0)) {
      bVar1 = false;
    }
    else {
      bVar1 = true;
    }

    iVar3 = sub_55aec0(local_c, &local_8);
    if ((iVar3 == 0) || (!bVar1)) {
      iVar3 = 0;
    }
    else {
      iVar3 = 1;
    }

    uVar5 = sub_53ca50(local_8); // get_random(99) < local_8
    if (uVar5 != 0) {

      uVar5 = sub_55b1c0(&local_4); // local_4 = random(GENERAL_PARAM_6172) + GENERAL_PARAM_6171

      pvVar2 = param_4;

      if ((uVar5 == 0) || (iVar3 == 0)) {
        iVar3 = 0;
      }
      else {
        iVar3 = 1;
      }

      if (local_4 != 0) {

        iVar4 = sub_56a9d0(this, this->field165_0xa8 + local_4, param_4);

        this_00 = param_1;

        if ((iVar4 == 0) || (iVar3 == 0)) {
          iVar3 = 0;
        }
        else {
          iVar3 = 1;
        }

        iVar4 = (**(code **)(param_1 + 0x1d8))(); // callback

        if (iVar4 != 0) {
          param_1 = NULL;

          iVar4 = sub_532050(this_00, param_3, &param_1);
          if ((iVar4 == 0) || (iVar3 == 0)) {
            bVar1 = false;
          }
          else {
            bVar1 = true;
          }

          iVar3 = sub_533190(this_00, param_3, param_1 + GENERAL_PARAM_6158, pvVar2);
          if ((iVar3 != 0) && (bVar1)) {
            return 1;
          }
          iVar3 = 0;
        }
      }
    }
  }
  return iVar3;
}
```

see [GENERAL_PARAM_6171](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/GENERAL_PARAM_6171) and [GENERAL_PARAM_6172](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/GENERAL_PARAM_6172)