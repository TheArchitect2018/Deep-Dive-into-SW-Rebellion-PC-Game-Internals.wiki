### summary
used in conjunction with foil table

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 35
| 1         | alliance    | easy       | 35
| 2         | alliance    | medium     | 35
| 3         | alliance    | hard       | 35
| 4         | empire      | easy       | 35
| 5         | empire      | medium     | 35
| 6         | empire      | hard       | 35
| 7         | multiplayer |    -       | 35

### usage
```c++
int sub_55cc40(intt param_1, int multiplier, int param_3, int param_4, int param_5, int param_6, int *outcome, int *output)
{
   int rc;
   int random;

   *outcome = 1;
   *output = 0;

   int prcnt = calculate_value(multiplier, GENERAL_PARAM_3589); // prcnt = (multiplier * GENERAL_PARAM_3589) / 100
   int input = (((param_1 - prcnt) - param_4) - param_5) - GENERAL_PARAM_3584;

   rc = get_value_from_table(FOIL_TABLE, input, output); // input < value2
   if (rc) {
       random = get_random(1 + 99);
       *outcome = (random < *output);  
   }

   return rc;  
}
```