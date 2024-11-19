### summary
used in creating a Bounty Hunter mission against Han Solo

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 100
| 1         | alliance    | easy       | 100
| 2         | alliance    | medium     | 100
| 3         | alliance    | hard       | 100
| 4         | empire      | easy       | 100
| 5         | empire      | medium     | 100
| 6         | empire      | hard       | 100
| 7         | multiplayer |    -       | 100

### usage
```c++
uint sub_545750(void *character)
{
  void *paVar1;
  uint success;
  uint *puVar2;
  void *this;
  int *piVar3;
  astruct_217 *paVar4;
  uint uVar5;
  void *this_00;
  uint local_24;
  void local_20 [2];
  void *local_18 [2];
  uint local_10;
  uVar5 = 1;

  success = sub_54577b(GENERAL_PARAM_6150); // get_random(99) < 100
  if (success != 0) {

    set_param_value_to_2(&local_24);
    uVar5 = sub_541da0(local_20, local_18, &local_24);
    
    if ((local_20[0] != 0) && (local_18[0].field0_0x0 != 0)) {
      puVar2 = sub_4ec1f0(&local_24);
      
      if ((puVar2 != NULL) && ((((local_20[0] + 0xac) & 1) == 0 && (((local_20[0] + 0x50) & 1) != 0)))) {
        
        this = sub_506050();
        paVar1 = character;
        
        this_00 = NULL;        
        if (this != NULL) {
          character = 0x3c000009; // BOUNTY_HUNTERS;
          this_00 = sub_4f6ef0(this, &character, this->field18_0x24 >> 6 & 3, paVar1, 1, 1);
        }

        piVar3 = sub_505fe0();
        uVar5 = (piVar3 != NULL);
        if (piVar3 != NULL) {
          character = 0x33000243; // HAN_SOLO;
          success = sub_555410(&character, 2, paVar1);
          if ((success == 0) || (uVar5 == 0)) {
            uVar5 = 0;
          }
          else {
            uVar5 = 1;
          }
        }

        if (this_00 != NULL) {
          paVar4 = make_id(this_00, &local_10);
          local_20[1] = 0x65000083; // MISSION_BOUNTY;
          character = 0x33000243;   // HAN_SOLO;
          success = sub_546170(&character, &local_20[1], paVar4, paVar1);
          if ((success == 0) || (uVar5 == 0)) {
            uVar5 = 0;
          }
          else {
            uVar5 = 1;
          }
        }
      }
    }
  }
  return uVar5;
}
```
