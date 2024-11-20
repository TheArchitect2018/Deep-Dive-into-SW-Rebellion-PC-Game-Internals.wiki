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
uint sub_50bc90(void *this, void *param_1)
{
  uint uVar1;
  int iVar2;
  uint local_8;
  uint local_4;
  
  uVar1 = this->field136_0x88 >> 5 & 1;
  if (uVar1 != 0) {
    uVar1 = sub_508af0(this, &local_8);
  }

  if (uVar1 != 0) {
    
    uVar1 = sub_508a00(this, &local_4);
    if (uVar1 != 0) {
    
      iVar2 = GENERAL_PARAM_7693;   // 1      
      if (local_8 == 0) {
        iVar2 = GENERAL_PARAM_7695; // -1
      }

      uVar1 = sub_50bb60(this, iVar2, local_4, param_1);
    }
  }
  return uVar1;
}
```