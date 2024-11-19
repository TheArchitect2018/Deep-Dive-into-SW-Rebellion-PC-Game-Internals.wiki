### summary
used in seeding units for a specific galaxy size, alliance specific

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
uint sub_55be40(int multiplier, int galaxy_size, uint *units_to_deploy)
{
  int part;
  uint value;
  int valid;
  
  *units_to_deploy = 0;
  if ((galaxy_size < 1) || (3 < galaxy_size)) {
    valid = 0;
  }
  else {
    valid = 1;
  }
  
  if (valid != 0) {

    part = SIDE_PARAM_5168_ALLIANCE;
    
    if (((galaxy_size != 1) && (part = SIDE_PARAM_5169_ALLIANCE, galaxy_size != 2)) && (part = *units_to_deploy, galaxy_size == 3)) {
      part = SIDE_PARAM_5170_ALLIANCE;
    }
    
    // calculate percentage 0 - 100
    value = sub_53c8f0(multiplier, part);
    *units_to_deploy = value;
  }
  return valid;
}
```
this code will be called in sub_51a3f0:
```c++
  rc = 0;

  if (pvVar1 != NULL) {

    multiplier = pvVar1->field88_0x58 - pvVar1->field89_0x5c;
    if (side == 2) {
      rc = sub_55bea0(multiplier, this->field92_galaxy_size, &units_to_deploy); // empire
    }
    else {
      rc = sub_55be40(multiplier, this->field92_galaxy_size, &units_to_deploy); // alliance
    }
  }
```