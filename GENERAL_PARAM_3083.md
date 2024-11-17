### summary
used in calculating the travel time for Han Solo (it was 12 Parsecs for Kessel Run!)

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
uint sub_570c90(void)
{
  return GENERAL_PARAM_3083;
}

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
      param = sub_570c90(); // get Han Solo's Travel Time value
      *param_3 = param;
    }
  }
  return found;
}
```