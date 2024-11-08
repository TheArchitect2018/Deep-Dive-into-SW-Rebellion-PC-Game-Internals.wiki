Escape Table used to calculate probability of an escape. see structure format [IntTableEntry](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/IntTableEntry)

### contents
```
entry: 1,  value1: -50, value2: 1
entry: 2,  value1: -49, value2: 2
entry: 3,  value1: -31, value2: 3
entry: 4,  value1: -11, value2: 5
entry: 5,  value1: 10,  value2: 10
entry: 6,  value1: 20,  value2: 15
entry: 7,  value1: 30,  value2: 20
entry: 8,  value1: 40,  value2: 25
entry: 9,  value1: 50,  value2: 30
```

### logic
the code can be found in sub_55cfb0() and the logic is as follows:

```c++
int sub_55cfb0(int param_1, int param_2, int param_3, int param_4, int param_5, int *result)
{
   int input = ((param_3 + param_2) - param_4) - param_5;
   int output = 0;
   int rc = 0;

   *result = 1;

   rc = get_value_from_table(ESCAPE_TABLE, input, &output)); // input < value2
   if (rc) {
       int random = get_random(1 + 99);
       *result = (random < output);
   }

   return rc;  
}
```
