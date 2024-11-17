### summary

this parameter is used to calculate space travel. 

### values
game_type |   side      | difficulty | value
| :---:   |   :---:     | :---:      | :---:
| 0       |    -        |   -        | 100
| 1       | alliance    |  easy      | 100
| 2       | alliance    | medium     | 100
| 3       | alliance    | hard       | 100
| 4       | empire      | easy       | 100
| 5       | empire      | medium     | 100
| 6       | empire      | hard       | 100
| 7       | multiplayer |   -        | 100

### usage

```c++
int sub_4f0870(void *this, uint param_1, uint *param_2, AutoClass99 *param_3)
{
  int iVar1;
  uint uVar2;
  
  iVar1 = sub_534a20(this, param_1, param_2, param_3);
  if (iVar1 != 0) {
    uVar2 = sub_4ec210(param_2);
    if (uVar2 == 0) {
      iVar1 = sub_4ed810(this, GENERAL_PARAM_1, param_3);
    }
  }
  return iVar1;
}
```

```c++
uint sub_4f5590(void *this, int param_1)
{
  uint uVar1;
  
  uVar1 = 0;
  if (((this->field80_0x50 & 0x40) != 0) && (param_1 != 0)) {
    uVar1 = GENERAL_PARAM_1;
  }
  return uVar1;
}
```

```c++
uint sub_541140(int param_1, int param_2, uint *param_3)
{
  void *character_ptr;
  uint param;
  bool found;
  
  found = true;
  *param_3 = GENERAL_PARAM_1;
  if (param_1 && !param_2) {
    character_ptr = sub_5060d0(); // get 0x33000243 (Han Solo)
    found = character_ptr != NULL;
    if (character_ptr != NULL) {
      param = get_param_3083(); // get Han Solo's Travel Time value
      *param_3 = param;
    }
  }
  return found;
}
```

```c++
// sub_55c070
int get_distance_between_systems(short *pt_system1, short *pt_system2)
{
  uint distance;
  
  distance = calculate_travel_distance(pt_system1, pt_system2, GENERAL_PARAM_1);
  return distance;
}
```

Additional usage can be found in sub_4ec240(), sub_540d90(), sub_546b20() and sub_554530() 
