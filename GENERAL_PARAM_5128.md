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
uint sub_55c9c0(void *param_1)
{
  void *paVar1;

  paVar1 = FUN_00561290(&stack0xffffffd8); // weird stack
  
  FUN_00561330(param_1, paVar1);
  FUN_005612e0();

  param_1->field4_0x0 = 0;

  FUN_0055c5d0(param_1);

  (param_1->field4_0x4).field_0x8 = 1;
  (param_1->field4_0x4).field_0xc = GENERAL_PARAM_5128;
  (param_1->field4_0x4).field10_0x10 = 1;
  (param_1->field4_0x4).field11_0x14 = GENERAL_PARAM_5127;
  return 1;
}
```