### summary
used in seeding galaxy, percent of units to deploy for alliance, small galaxy

### values
| game_type |   side      | difficulty | ALLIANCE | empire
| :---:     |   :---:     | :---:      | :---:    | :---:
| 0         |    -        |    -       | 33       | 33
| 1         | alliance    | easy       | 33       | 33
| 2         | alliance    | medium     | 25       | 38
| 3         | alliance    | hard       | 25       | 38
| 4         | empire      | easy       | 33       | 33
| 5         | empire      | medium     | 38       | 25
| 6         | empire      | hard       | 38       | 25
| 7         | multiplayer |    -       | 28       | 28

### usage
```c++
uint sub_55be40(int multiplier, int side, uint *units_to_deploy)
{
  int part;
  uint value;
  int valid;
  
  *units_to_deploy = 0;
  if ((side < 1) || (3 < side)) {
    valid = 0;
  }
  else {
    valid = 1;
  }
  
  if (valid != 0) {
    
    if (((side != 1) && (part = SIDE_PARAM_5169_ALLIANCE, side != 2)) && (part = *units_to_deploy, side == 3)) {
      part = SIDE_PARAM_5170_EMPIRE; // neutral
    }
    else {
      part = SIDE_PARAM_5168_ALLIANCE;
    }
    
    // calculate percentage 0 - 100
    value = sub_53c8f0(multiplier, part);
    *units_to_deploy = value;
  }
  return valid;
}
```