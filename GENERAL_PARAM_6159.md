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
int sub_56a110(void *this, void *param_1, uint param_2, uint param_3, void *param_4)
{
  bool bVar1;
  void *pvVar2;
  uint success;
  int *piVar4;
  uint uVar5;
  uint *puVar6;
  int iVar7;
  int iVar8;
  
  uVar5 = param_3;
  iVar8 = 1;
  param_3 = 0;

  success = sub_53ca50(param_2);  // get_random(99) < param_2
  if (success != 0) {
    uVar5 = 1;
    param_2 = 0;
    iVar8 = sub_584d30(this,&param_2);
    piVar4 = sub_506000();
    if ((piVar4 == (int *)0x0) || (iVar8 == 0)) {
      iVar8 = 0;
    }
    else {
      iVar8 = 1;
    }
    if ((param_2 != 0) && (piVar4 != (int *)0x0)) {
      set_param_value_to_2(&param_3);
      pvVar2 = param_4;

      uVar5 = sub_55e450(param_2, this->field33_0x24 >> 6 & 3, &param_3, param_4);
      if ((uVar5 == 0) || (iVar8 == 0)) {
        iVar8 = 0;
      }
      else {
        iVar8 = 1;
      }

      puVar6 = FUN_004ec1f0(&param_3);
      if (puVar6 != (uint *)0x0) {

        iVar7 = sub_5698c0(this, &param_3, pvVar2);
        if ((iVar7 == 0) || (iVar8 == 0)) {
          bVar1 = false;
        }
        else {
          bVar1 = true;
        }

        iVar8 = sub_520a40(this, 3, pvVar2);
        if ((iVar8 == 0) || (!bVar1)) {
          iVar8 = 0;
        }
        else {
          iVar8 = 1;
        }

        iVar7 = (**(code **)(param_1->field0_0x0 + 0x1d8))(); // callback
        if (iVar7 != 0) {

          iVar7 = sub_532920(param_1, param_1->field97_0x64 + GENERAL_PARAM_6159, pvVar2);
          if ((iVar7 == 0) || (iVar8 == 0)) {
            iVar8 = 0;
          }
          else {
            iVar8 = 1;
          }
        }
      }
    }
  }
  return iVar8;
}
``