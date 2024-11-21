### summary
unknown

### values
game_type |   side      | difficulty | value
| :---:   |   :---:     | :---:      | :---:
| 0       |    -        |   -        | 100
| 1       | alliance    | easy       | 100
| 2       | alliance    | medium     | 100
| 3       | alliance    | hard       | 100
| 4       | empire      | easy       | 100
| 5       | empire      | medium     | 100
| 6       | empire      | hard       | 100
| 7       | multiplayer |   -        | 100

### usage
```c++
uint sub_558390(int param_1)
{
  uint percent;
  
  if (param_1 == 0) {
    param_1 = 1;
  }

  // percent = (GENERAL_PARAM_7763 * 100) / param_1; 
  percent = sub_53c8d0(GENERAL_PARAM_7763, 100, param_1);
  
  return percent;
}
```

usage below:

```c++
uint sub_5063f0(void *this, uint param_1)
{
  if (param_1 == 1) {
    return this->field61_0x58;
  }
  return 100 - this->field61_0x58;
}

uint sub_50a430(void *this, void *param_1)
{
  uint value1;
  uint value2;
  uint value3;
  
  value1 = 100;
  value2 = this->field24_0x24 >> 6 & 3;

  if (value2 == 1) {
    value3 = 1;
  }
  else if (value2 == 2) {
    value3 = 2;
  }
  else {
    value3 = 0;
  }

  if (value3 != 0) {
    value3 = sub_5063f0(this, value3);
    value1 = sub_558390(value3);        // GENERAL_PARAM_7763
  }

  return sub_5090b0(this, value1, param_1); // apply
}
```