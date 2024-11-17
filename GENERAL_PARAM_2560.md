### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 80
| 1         | alliance    | easy       | 80
| 2         | alliance    | medium     | 80
| 3         | alliance    | hard       | 80
| 4         | empire      | easy       | 80
| 5         | empire      | medium     | 80
| 6         | empire      | hard       | 80
| 7         | multiplayer |    -       | 80

### usage
```c++
uint sub_53d0d0(int value, uint *output)
{
  *output = GENERAL_PARAM_2560 <= value;
  return 1;
}

void sub_4ee390(void *this, void *param_1)
{
  uint uVar1;
  uint local_4;
  
  local_4 = 0;
  uVar1 = sub_53d0d0((int)this->field137_0x8c,&local_4);
  if (uVar1 != 0) {
    sub_4edc80(this, local_4, param_1);
  }
  return;
}
```
