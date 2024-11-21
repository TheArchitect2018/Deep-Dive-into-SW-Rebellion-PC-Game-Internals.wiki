### summary
unknown

### values
game_type |   side      | difficulty | value
| :---:   |   :---:     | :---:      | :---:
| 0       |    -        |   -        | 60
| 1       | alliance    | easy       | 60
| 2       | alliance    | medium     | 60
| 3       | alliance    | hard       | 60
| 4       | empire      | easy       | 60
| 5       | empire      | medium     | 60
| 6       | empire      | hard       | 60
| 7       | multiplayer |   -        | 60

### usage
```c++
uint sub_558800(int param_1)
{
  if (GENERAL_PROPERTY_CAT15_7760 <= param_1) {
    return 1;
  }
  return (100 - param_1 < GENERAL_PROPERTY_CAT15_7760) + 2;
}
```