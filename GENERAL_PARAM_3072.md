### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 25
| 1         | alliance    | easy       | 25
| 2         | alliance    | medium     | 25
| 3         | alliance    | hard       | 25
| 4         | empire      | easy       | 25
| 5         | empire      | medium     | 25
| 6         | empire      | hard       | 25
| 7         | multiplayer |    -       | 25

### usage
```c++
void *sub_55e9d0(void *param_1, void *param_2, void *param_3)
{
   // code excluded 

      paVar7 = param_2;
      iVar4 = GENERAL_PARAM_3084;
      paVar10 = param_3;
      if ((paVar9->field_0xac & 1) == 0) {
        iVar5 = paVar2->field_0x8c - paVar9->field_0x8c;
        if (0 < iVar5) {
          uVar6 = sub_53c8f0(iVar5, GENERAL_PARAM_3072); // calculate percentage
          iVar4 = max_value(iVar4,uVar6);
        }
        paVar10 = param_3;
        iVar4 = sub_4ed4f0(paVar9, paVar9->field_0x8e + iVar4, param_3);
        if ((iVar4 == 0) || (paVar7 == NULL)) {
          param_2 = 0;
        }
        else {
          param_2 = 1;
        }
      }

  // code excluded 
}
```