### summary
fleet 1 location probability between Yavin and HQ 

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 50
| 1         | alliance    | easy       | 50
| 2         | alliance    | medium     | 50
| 3         | alliance    | hard       | 50
| 4         | empire      | easy       | 50
| 5         | empire      | medium     | 50
| 6         | empire      | hard       | 50
| 7         | multiplayer |    -       | 50

### usage
```c++
int sub_0055bcd0(int *outcome)
{
  uint uVar1;
  
  uVar1 = sub_53ca50(GENERAL_PARAM_5129); // get_random(99) < GENERAL_PARAM_5129
  *outcome = uVar1;
  return 1;
}
```

the above gets called when seeding the galaxy. the logic can be found in sub_51a100() and looks like this:

```c++
   uint fleet_on_yavin = 1;
   
   sub_0055bcd0(&fleet_on_yavin); // 50/50 chance to place fleet on yavin

   if (!fleet_on_yavin) {
      system = &this->field340_0x154; // HQ planet
   }
   else {
      system = 0x92000121; // PLANET_YAVIN
   }
```