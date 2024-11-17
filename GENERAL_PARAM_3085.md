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
void *sub_55e9d0(void *param_1, void *param_2, void *param_3)
{
   // code excluded 

    iVar4 = GENERAL_PARAM_3085;
    if ((paStack_5c != NULL) && ((paVar9->field_0xac & 1) == 0)) {
      iVar5 = paStack_5c->field_0x8c - &paVar9->field_0x8c;
      if (0 < iVar5) {
        uVar6 = sub_53c8f0(iVar5, GENERAL_PARAM_3073);  // calculate percentage 
        iVar4 = max_value(iVar4,uVar6);
      }
      iVar4 = sub_4ed4f0(paVar9, paVar9->field_0x8e + iVar4, paVar10);
      if ((iVar4 == 0) || (paVar2 == NULL)) {
        param_2 = 0;
      }
      else {
        param_2 = 1;
      }
    }
  // code excluded 
}
```