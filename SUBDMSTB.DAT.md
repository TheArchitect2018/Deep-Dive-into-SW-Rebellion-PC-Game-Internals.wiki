Subdue Mission Table used to calculate outcome of a subdue mission. see structure format [IntTableEntry](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/IntTableEntry)

### contents
```
entry: 1,  value1: -20, value2: 1
entry: 2,  value1: -10, value2: 3
entry: 3,  value1: 0,   value2: 5
entry: 4,  value1: 10,  value2: 10
entry: 5,  value1: 20,  value2: 20
entry: 6,  value1: 30,  value2: 30
entry: 7,  value1: 40,  value2: 40
entry: 8,  value1: 50,  value2: 50
entry: 9,  value1: 60,  value2: 60
entry: 10, value1: 70,  value2: 70
entry: 11, value1: 80,  value2: 80
entry: 12, value1: 90,  value2: 90
entry: 13, value1: 100, value2: 99
```

### logic
the code can be found in sub_55af50() and the logic is as follows:

```c++
int sub_55af50(int param_1, int param_2, int param_3, int *result)
{
   int input = (param_3 - param_2) + param_1;
   int output = 0;
   int rc = 0;
   
   *result = 0;

   rc = get_value_from_table(SUBDMS_TABLE, input, &output); // input < value2
   if (rc) {
      *result = output;
   }
   return rc;
}
```
