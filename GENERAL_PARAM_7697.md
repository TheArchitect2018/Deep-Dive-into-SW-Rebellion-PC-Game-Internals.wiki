### summary
unknown

### values
game_type |   side      | difficulty | value
| :---:   |   :---:     | :---:      | :---:
| 0       |    -        |   -        | -1
| 1       | alliance    | easy       | -1
| 2       | alliance    | medium     | -1
| 3       | alliance    | hard       | -1
| 4       | empire      | easy       | -1
| 5       | empire      | medium     | -1
| 6       | empire      | hard       | -1
| 7       | multiplayer |   -        | -1

### usage
```c++
uint sub_50bc10(void *this, void *param_1)
{
  uint uVar1;
  
  uVar1 = this->field133_0x88 >> 2 & 1;
  if (uVar1 != 0) {
    uVar1 = sub_50bb60(this, GENERAL_PARAM_7697, this->field36_0x24 >> 6 & 3, param_1);
  }
  return uVar1;
}
```