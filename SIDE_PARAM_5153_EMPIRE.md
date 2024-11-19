### summary
unknown

### values
| game_type |   side      | difficulty | alliance | EMPIRE
| :---:     |   :---:     | :---:      | :---:    | :---:
| 0         |    -        |    -       | 100      | 100   
| 1         | alliance    | easy       | 100      | 100  
| 2         | alliance    | medium     | 100      | 100  
| 3         | alliance    | hard       | 100      | 100  
| 4         | empire      | easy       | 100      | 100  
| 5         | empire      | medium     | 100      | 100  
| 6         | empire      | hard       | 100      | 100  
| 7         | multiplayer |    -       | 100      | 100  

### usage
```c++
uint sub_55c620(uint *param_1, uint *param_2, void *param_3)
{
  byte bVar1;
  void *paVar2;
  int value1;
  int value2;
  uint side;
  
  paVar2 = sub_561290(&stack0xffffffd8); // weird stack
  sub_561330(param_3,paVar2);
  sub_5612e0();

  if (((*param_2 ^ *param_1) & 3) != 0) {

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

    if ((*param_1 & 0x30) == 0) {

      if ((*param_2 & 0x30) == 0) {
      
        if (side != 1) {
          value1 = SIDE_PARAM_5153_EMPIRE; // 100
        }
        else {
          value1 = SIDE_PARAM_5153_ALLIANCE; // 100
        }

        side = *param_1 & 3;
        bVar1 = *param_2;
        
        if ((side == 1) || (value2 = 0, (bVar1 & 3) == 1)) {
          value2 = SIDE_PARAM_5152_ALLIANCE; // 1
        }
        
        if ((side == 2) || ((bVar1 & 3) == 2)) {
          value2 = value2 + SIDE_PARAM_5152_EMPIRE; // 1
        }
      }
      else {
        if (side == 1) {
          value1 = SIDE_PARAM_5185_ALLIANCE; // 101
          value2 = SIDE_PARAM_5184_ALLIANCE; // 0
        }
        else {
          value1 = SIDE_PARAM_5185_EMPIRE; // 101
          value2 = SIDE_PARAM_5184_EMPIRE; // 0
        }
      }
    }
    else if ((param_2 & 0x30) == 0) {
      if (side == 1) {
        value1 = SIDE_PARAM_5187_ALLIANCE; // 101
        value2 = SIDE_PARAM_5186_ALLIANCE; // 10
      }
      else {
        value1 = SIDE_PARAM_5187_EMPIRE; // 101
        value2 = SIDE_PARAM_5186_EMPIRE; // 10
      }
    }
    else {
      if (side != 1) {
        value1 = SIDE_PARAM_5189_EMPIRE; // 101
        value2 = SIDE_PARAM_5188_EMPIRE; // 0
      }
      else {
        value1 = SIDE_PARAM_5189_ALLIANCE; // 101
        value2 = SIDE_PARAM_5188_ALLIANCE; // 0
      }
    }

    (param_3->field4_0x4).field3_0xc = value1;
    (param_3->field4_0x4).field5_0x14 = value2;
  }
  return 1;
}
```
