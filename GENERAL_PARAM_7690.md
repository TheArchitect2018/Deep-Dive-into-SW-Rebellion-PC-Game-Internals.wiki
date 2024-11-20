### summary
unknown

### values
game_type |   side      | difficulty | value
| :---:   |   :---:     | :---:      | :---:
| 0       |    -        |   -        | 70
| 1       | alliance    | easy       | 70
| 2       | alliance    | medium     | 70
| 3       | alliance    | hard       | 70
| 4       | empire      | easy       | 70
| 5       | empire      | medium     | 70
| 6       | empire      | hard       | 70
| 7       | multiplayer |   -        | 70

### usage
```c++
uint sub_558840(int param_1)
{
  return (GENERAL_PARAM_7690 <= param_1) - 1 & GENERAL_PARAM_7689; // 70, 0xfff6
}
```