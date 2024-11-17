### summary
used in conjunction with decoy table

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
int sub_55cbe0(int param_1, int param_2, int multiplier, int param_4, int fdecoy, int *outcome, int *output)
{
   int rc;
   int random;
   int table_id = fdecoy ? FDECOY_TABLE : TDECOY_TABLE;

   *outcome = 1;
   *output = 0;

   int prcnt = calculate_value(multiplier, GENERAL_PARAM_3588); // prcnt = (multiplier * GENERAL_PARAM_3588) / 100
   int input = (param_2 - param_4) - prcnt;

   rc = get_value_from_table(table_id, input, output); // input < value2
   if (rc) {
       random = get_random(1 + 99);
       *outcome = (random < *output);  
   }

   return rc;  
}
```