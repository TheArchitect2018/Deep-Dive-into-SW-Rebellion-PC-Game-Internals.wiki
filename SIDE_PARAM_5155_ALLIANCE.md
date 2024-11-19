### summary
unknown

### values
| game_type |   side      | difficulty | ALLIANCE | empire
| :---:     |   :---:     | :---:      | :---:    | :---:
| 0         |    -        |    -       | 100      | 90
| 1         | alliance    | easy       | 100      | 90
| 2         | alliance    | medium     | 100      | 90
| 3         | alliance    | hard       | 100      | 90
| 4         | empire      | easy       | 100      | 90
| 5         | empire      | medium     | 100      | 90
| 6         | empire      | hard       | 100      | 90
| 7         | multiplayer |    -       | 100      | 90

### usage
```c++
uint sub_55c7e0(uint *param_1, uint *param_2, void *param_3)
{
  void *paVar1;
  uint side;
  int value1;
  int value2;

  paVar1 = sub_561290(&stack0xffffffd8); // weird stack
  sub_561330(param_3,paVar1);
  sub_05612e0();
  
  if (((*param_1 ^ *param_2) & 3) != 0) {
    value1 = *param_1 & 3;
    side = *param_2 & 3;
  
    if (value1 == 3) {
      if (side == 3) {
        value1 = 3;
      }
      else {
        value1 = 2 - (side != 1);
      }
    }
  
    if (side == 3) {
      if (value1 == 3) {
        side = 3;
      }
      else {
        side = 2 - (value1 != 1);
      }
    }
  
    *param_3 = 0;
    sub_55c5d0(param_3);

    (param_3->field4_0x4).field2_0x8 = value1;
    (param_3->field4_0x4).field4_0x10 = side;

    if (side != 1) {
      value1 = SIDE_PARAM_5155_EMPIRE; // 90
    }
    else {
      value1 = SIDE_PARAM_5155_ALLIANCE; // 100
    }

    if (((*param_1 & 3) == 1) || (value2 = 0, (*param_2 & 3) == 1)) {
      value2 = SIDE_PARAM_5154_ALLIANCE; // 10
    }

    if (((*param_1 & 3) == 2) || (((byte)*param_2 & 3) == 2)) {
      value2 = value2 + SIDE_PARAM_5154_EMPIRE; // 5
    }

    (param_3->field4_0x4).field3_0xc = value1;
    (param_3->field4_0x4).field5_0x14 = value2;
  }
  return 1;
}
```