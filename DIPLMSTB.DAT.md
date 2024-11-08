Diplomacy Mission Table used to calculate outcome for diplomacy missions. see structure format [IntTableEntry](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/IntTableEntry)

### contents
```
entry: 1,  value1: -39, value2: 1
entry: 2,  value1: -29, value2: 3
entry: 3,  value1: -19, value2: 5
entry: 4,  value1: -9,  value2: 10
entry: 5,  value1: 0,   value2: 20
entry: 6,  value1: 10,  value2: 30
entry: 7,  value1: 20,  value2: 40
entry: 8,  value1: 30,  value2: 50
entry: 9,  value1: 40,  value2: 60
entry: 10, value1: 50,  value2: 70
```

### logic
the code can be found in sub_55ae50() and the logic is as follows:

```c++
int sub_55ae50(int diplomacy_rating, int param_2, int param_3, int *result)
{
   int input = (param_3 - param_2) + diplomacy_rating;
   int output = 0;
   int rc = 0;

   rc = get_value_from_table(DIPLMS_TABLE, input, &output); // input < value2
   if (rc) {
      *result = output;
   }
   return rc;
}
```

> [!NOTE]
> DIPLMS_TABLE is also referenced in sub_438fd0(), sub_4393e0() and sub_4394b0()