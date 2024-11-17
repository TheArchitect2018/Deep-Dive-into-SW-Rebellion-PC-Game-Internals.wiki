the code that loads the side param tables can be found starting with sub_5933f0() which reads the header, and each entry using sub_583f50().

```C++
uint sub_583f50(void *this, void *_ifstream)
{
  byte *buf;
  int i, j;
  
  sub_58df80(this, _ifstream); // reads first 3 x u32: entry, unknown, param_id 
  buf = (byte *)(this + 9);

  i = 8;
  do {

    j = 2;
    do {
      read_file_4bytes(_ifstream, buf);
      buf += 4;
      j--;
    } while (j != 0);
    i--;
  } while (i != 0);

  return 1;
}
```

see [Game Parameters](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/Game-Parameters) for info about each parameter and their usage.