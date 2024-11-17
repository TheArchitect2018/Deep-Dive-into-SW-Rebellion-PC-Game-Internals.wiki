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
uint sub_55e9d0(void *param_1, void *param_2, void *param_3)
{
   // code excluded 

LAB_0055ebfd:
    iVar4 = sub_5328a0(paVar9,*(short *)&paVar9->field_0x62 + GENERAL_PROPERTY_CAT5_2578, &local_44);
    if ((iVar4 == 0) || (!found)) {
      found = false;
    }
    else {
      found = true;
    }
  }
  if (local_60 != 0) {
    iVar4 = sub_5328a0(paVar2,*(short *)&paVar2->field_0x62 + GENERAL_PROPERTY_CAT5_2578, &local_44);
    if ((iVar4 == 0) || (!found)) {
      found = false;
    }
    else {
      found = true;
    }
  }

  // code excluded 
}
```