### summary
used in calculating travel distances between two points (Euclidean Distance)

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 5
| 1         | alliance    | easy       | 5
| 2         | alliance    | medium     | 5
| 3         | alliance    | hard       | 5
| 4         | empire      | easy       | 5
| 5         | empire      | medium     | 5
| 6         | empire      | hard       | 5
| 7         | multiplayer |    -       | 5

### usage
```c++
uint sub_55c090(short *pt_system1, short *pt_system2, int space_travel_time_base)
{
  int distance;
  uint rc;
  
  rc = 0;
  distance = sub_55c030(pt_system1, pt_system2); // calculate distance between 2 points
  if (distance != 0) {
    rc = sub_53c8f0(distance / GENERAL_PARAM_5120, space_travel_time_base); // calculate percentage
    if (rc == 0) {
      rc = 1;
    }
  }
  return rc;
}

int sub_55c070(short *pt_system1, short *pt_system2)
{
  uint distance;
  distance = sub_55c090(pt_system1, pt_system2, GENERAL_PARAM_1);
  return distance;
}
```

see [GENERAL_PARAM_1](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/GENERAL_PARAM_1)