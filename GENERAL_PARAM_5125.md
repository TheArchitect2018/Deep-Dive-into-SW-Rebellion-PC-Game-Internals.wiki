### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 0
| 1         | alliance    | easy       | 0
| 2         | alliance    | medium     | 0
| 3         | alliance    | hard       | 0
| 4         | empire      | easy       | 0
| 5         | empire      | medium     | 0
| 6         | empire      | hard       | 0
| 7         | multiplayer |    -       | 0

### usage
```c++
uint sub_55c920(void *param_1)
{
  int uVar1;
  uint uVar2;
  void *paVar2;

  paVar2 = FUN_00561290(&stack0xffffffd8); // weird stack
  FUN_00561330(param_1,paVar2);
  FUN_005612e0();

  param_1->field_0x0 = 1;

  FUN_0055c5d0(param_1);

  (param_1->field4_0x4).field_0x8 = 1;

  uVar1 = GENERAL_PARAM_5126;

  (param_1->field4_0x4).field10_0x10 = 1;
  (param_1->field4_0x4).field_0xc = uVar1;
  (param_1->field4_0x4).field11_0x14 = GENERAL_PARAM_5125;
  
  return 1;
}
```