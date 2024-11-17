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
void *sub_55e9d0(void *param_1, void *param_2, void *param_3)
{
   // code excluded 

    if (((paStack_54 != NULL) && ((local_50->field_0xac & 1) == 0)) && (local_50->field_0xac & 0x10) != 0)) {
      iVar5 = paStack_54->field_0x8c - local_50->field_0x8c;
      if (0 < iVar5) {
        uVar6 = sub_53c8f0(iVar5, GENERAL_PARAM_3074);  // calculate percentage 
        iVar4 = max_value(iVar4, uVar6);
      }
      iVar4 = sub_4ed4f0(paVar2, paVar2->field_0x8e + iVar4, paVar10);
      if ((iVar4 == 0) || (paVar9 == NULL)) {
        param_2 = 0;
      }
      else {
        param_2 = 1;
      }
    }

  // code excluded 
}
```