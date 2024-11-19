### summary
unknown

### values
| game_type |   side      | difficulty | ALLIANCE | empire
| :---:     |   :---:     | :---:      | :---:    | :---:
| 0         |    -        |    -       | 101      | 101
| 1         | alliance    | easy       | 101      | 101
| 2         | alliance    | medium     | 101      | 101
| 3         | alliance    | hard       | 101      | 101
| 4         | empire      | easy       | 101      | 101
| 5         | empire      | medium     | 101      | 101
| 6         | empire      | hard       | 101      | 101
| 7         | multiplayer |    -       | 101      | 101

### usage
```c++
void *sub_55c0d0(uint param_1, int side, void *param_3)
{
  void *paVar1;
  uint *filter_ptr;
  int value1;
  int value2;
  bool is_neutral;
  uint uStack_54;
  uint filter [11];
  void *current_entry;
  
  current_entry = param_3;
  paVar1 = FUN_00561290((astruct_242 *)(filter + 4));
  uStack_54 = 0x55c10b;
  FUN_00561330(param_3,(astruct_243 *)paVar1);
  FUN_005612e0();

  // validate input params
  if ((param_1 < 1) || (param_3 = 1, 3 < param_1)) {
    param_3 = (astruct_241 *)0x0;
  }

  if ((param_3 != NULL) && (param_3 = (param_1 != 3), param_3 != NULL)) {

    *current_entry = 0;
    
    is_neutral = side == 0;
    
    if (is_neutral) {
      filter[0] = 0x92; // rim systems
      filter[1] = 0x94;
      filter_ptr = filter;      // filter_ptr = &filter[0]
    }
    else {
      filter[2] = 0x90; // core systems
      filter[3] = 0x92;
      filter_ptr = filter + 2;  // filter_ptr = &filter[2]
    }

    AutoClass306::copy_from(&uStack_54,filter_ptr);
    FUN_0055c5d0(current_entry);
    
    (current_entry->field4_0x4).field2_0x8 = param_1;
    (current_entry->field4_0x4).field4_0x10 = param_1;

    if (side == 0) {

      if (param_1 != 1) {
        value1 = SIDE_PARAM_5128_EMPIRE;    // -1
        value2 = SIDE_PARAM_5129_EMPIRE;    // 101
      }
      else {
        value1 = SIDE_PARAM_5128_ALLIANCE;  // -2
        value2 = SIDE_PARAM_5129_ALLIANCE;  // 101
      }
    }
    else {

      if (param_1 != 1) {
        value1 = SIDE_PARAM_5130_EMPIRE;    // -3
        value2 = SIDE_PARAM_5131_EMPIRE;    // 101
      }
      else {
        value1 = SIDE_PARAM_5130_ALLIANCE;  // -4 
        value2 = SIDE_PARAM_5131_ALLIANCE;  // 101
      }
    }

    (current_entry->field4_0x4).field3_0xc = value2;
    (current_entry->field4_0x4).field5_0x14 = value1;
  }
  return param_3;
}
```