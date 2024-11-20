### summary
unknown

### values
game_type |   side      | difficulty | value
| :---:   |   :---:     | :---:      | :---:
| 0       |    -        |   -        | 0
| 1       | alliance    | easy       | 0
| 2       | alliance    | medium     | 0
| 3       | alliance    | hard       | 0
| 4       | empire      | easy       | 0
| 5       | empire      | medium     | 0
| 6       | empire      | hard       | 0
| 7       | multiplayer |   -        | 0

### usage
```c++
uint sub_50bc40(void *this, void *param_1)
{
  uint uVar1;
  
  uVar1 = this->field133_0x88 >> 8 & 1;
  if (((uVar1 != 0) && ((this->field36_0x24 & 0xc0) == 0x80)) && ((this->field133_0x88 & 4) == 0)) {                    
    uVar1 = sub_50bb60(this, GENERAL_PARAM_7691, this->field36_0x24 >> 6 & 3, param_1);
  }
  return uVar1;
}
```