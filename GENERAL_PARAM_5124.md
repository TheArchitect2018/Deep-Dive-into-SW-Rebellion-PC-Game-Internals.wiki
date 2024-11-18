### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 101
| 1         | alliance    | easy       | 101
| 2         | alliance    | medium     | 101
| 3         | alliance    | hard       | 101
| 4         | empire      | easy       | 101
| 5         | empire      | medium     | 101
| 6         | empire      | hard       | 101
| 7         | multiplayer |    -       | 101

### usage
```c++
void *sub_55c260(uint param_1, int rim, void *param_3)
{
  void *paVar1;
  void *paVar2;
  uint *filter;
  int v1;
  int v2;
  uint uStack_54;
  uint local_38 [11];
  
  paVar1 = param_3;
  paVar2 = sub_561290(local_38 + 4);
  uStack_54 = 0x55c29b; // weird stack variable

  sub_561330(param_3, paVar2);
  sub_5612e0();
  
  if ((param_1 < 1) || (param_3 = 1, 3 < param_1)) {
    param_3 = NULL;
  }
  
  if ((param_3 != NULL) && (param_3 = (param_1 != 3), param_3 != NULL)) {

    *paVar1 = 0;
    
    if (rim == 0) {

      local_38[0] = 0x92; // 146 Rim Systems
      local_38[1] = 0x94; // 148
      filter = local_38;
    }
    else {

      local_38[2] = 0x90; // 144 Core Systems
      local_38[3] = 0x92; // 146
      filter = local_38 + 2;
    }
    
    copy_from(&uStack_54, filter); // copy filter 
    sub_55c5d0(paVar1);

    (paVar1->field4_0x4).field_0x8 = param_1;
    (paVar1->field4_0x4).field10_0x10 = param_1;

    v1 = GENERAL_PARAM_5122; // 90
    v2 = GENERAL_PARAM_5121; // -2

    if (rim != 0) {

      v1 = GENERAL_PARAM_5124; // 101
      v2 = GENERAL_PARAM_5123; // -10
    }

    (paVar1->field4_0x4).field_0xc = v1;
    (paVar1->field4_0x4).field11_0x14 = v2;
  }

  return param_3;
}
```