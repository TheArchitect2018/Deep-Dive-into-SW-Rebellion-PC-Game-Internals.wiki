### summary
unknown, max threshold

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
int sub_556d50(int param1, int param2, int *output) {

  int random;
  int prcnt;

  if (param1 < 1) {
    *output = 7;
    return 1;
  }
  if (param2 == 0) {
    *output = 1;
    return 1;
  }

  random = get_random(1 + GENERAL_PARAM_2049);
  prcnt = get_percent(param2, param2 + param1);  // percent = (param2 * 100) / (param2 + param1)
  
  if (GENERAL_PARAM_2050 <= prcnt + random) {
     
     random = get_random(1 + GENERAL_PARAM_2051);
     
     table_ptr = get_param_table(CSCRHT_TABLE, random); // random < value1
     if (table_ptr != NULL) {
        *output = table_ptr->value2;
     }
     else {
         return 0;
     }
  }
  return 1;
}
```
see also [CSCRHTTB.DAT](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/CSCRHTTB.DAT)