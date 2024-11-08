Informant Table. see structure format [IntTableEntry](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/IntTableEntry)

### contents
```
entry: 1, value1: 1, value2: 1
entry: 2, value1: 2, value2: 2
entry: 3, value1: 3, value2: 3
entry: 4, value1: 4, value2: 4
entry: 5, value1: 5, value2: 7
entry: 6, value1: 6, value2: 8
entry: 7, value1: 7, value2: 9
entry: 8, value1: 8, value2: 10
```

### logic
the code can be found in sub_558530() and the logic is as follows:

```c++
int sub_558530(int *result)
{
   int rc;
   int random;
   int input;
   int output = 0;

   *result = 0;

   random = get_random(1 + GENERAL_PARAM_7710);
   input = random + GENERAL_PARAM_7709;
   rc = get_value_from_table(INFORM_TABLE, input, &output); // input < value2
   if (rc) {
      *result = output;
   }
   return rc;  
}
```

> [!NOTE]
> there is further calculation done in the callee sub_50c680() of the output and processed in sub_0050c710().