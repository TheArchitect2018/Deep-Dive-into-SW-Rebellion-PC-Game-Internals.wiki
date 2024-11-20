### summary
unknown

### values
game_type |   side      | difficulty | value
| :---:   |   :---:     | :---:      | :---:
| 0       |    -        |   -        | -10
| 1       | alliance    | easy       | -10
| 2       | alliance    | medium     | -10
| 3       | alliance    | hard       | -10
| 4       | empire      | easy       | -10
| 5       | empire      | medium     | -10
| 6       | empire      | hard       | -10
| 7       | multiplayer |   -        | -10

### usage
```c++
uint sub_558840(int param_1)
{
  return (GENERAL_PARAM_7690 <= param_1) - 1 & GENERAL_PARAM_7689; // 70, 0xfff6
}
```