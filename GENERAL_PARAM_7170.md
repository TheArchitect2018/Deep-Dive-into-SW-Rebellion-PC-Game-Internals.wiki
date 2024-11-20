### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 30
| 1         | alliance    | easy       | 30
| 2         | alliance    | medium     | 30
| 3         | alliance    | hard       | 30
| 4         | empire      | easy       | 30
| 5         | empire      | medium     | 30
| 6         | empire      | hard       | 30
| 7         | multiplayer |    -       | 30

### usage
```c++
uint sub_530b40(void *this, int param_1, void *param_2)
{
  uint uVar1;
  void *ptr;
  
  uVar1 = sub_4fa9b0(this, param_1, param_2);
  if ((uVar1 != 0) && (param_1 != 0)) {

    sub_53e9a0(&this->field_0xcc, GENERAL_PARAM_7168); // 10

    ptr = &this->field209_0xd4;

    sub_53e9a0(ptr, GENERAL_PARAM_7169); // 30
    sub_53e9e0(ptr, GENERAL_PARAM_7170); // 30

    uVar1 = FUN_0053e1c0(0x381, 1, this, ptr, param_2);
  }
  return uVar1;
}
```