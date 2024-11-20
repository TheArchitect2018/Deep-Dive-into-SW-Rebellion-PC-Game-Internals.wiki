### summary
unknown

### values
game_type |   side      | difficulty | value
| :---:   |   :---:     | :---:      | :---:
| 0       |    -        |   -        | 10
| 1       | alliance    | easy       | 10
| 2       | alliance    | medium     | 10
| 3       | alliance    | hard       | 10
| 4       | empire      | easy       | 10
| 5       | empire      | medium     | 10
| 6       | empire      | hard       | 10
| 7       | multiplayer |   -        | 10

### usage
```c++
uint sub_558570(uint *output)
{
  uint value;
  
  value = sub_53ca50(GENERAL_PARAM_7716); // get_random(99) < GENERAL_PARAM_7716 (10)
  *output = value;
  return 1;
}
```
