### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 100
| 1         | alliance    | easy       | 100
| 2         | alliance    | medium     | 100
| 3         | alliance    | hard       | 100
| 4         | empire      | easy       | 100
| 5         | empire      | medium     | 100
| 6         | empire      | hard       | 100
| 7         | multiplayer |    -       | 100

### usage
```c++
int sub_5497f0(void *param_1, void *param_2)
{
    // code removed

    if (param_1[1].field41_0x2c < GENERAL_PARAM_6151) { // < 100
      local_54 = 2;
      iVar6 = sub_4edeb0(param_1,SIDE_NEUTRAL,(AutoClass99 *)paVar1);
      if ((iVar6 == 0) || (!bVar7)) {
        bVar7 = false;
      }
      else {
        bVar7 = true;
      }
      iVar6 = FUN_005481d0(paVar1);
      if ((iVar6 == 0) || (!bVar7)) goto LAB_00549c15;
      bVar7 = true;
    }
    else {

    // code removed
}
```
