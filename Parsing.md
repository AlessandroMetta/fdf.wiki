For the parsing, I decide to use an array, but since we have two value for every point, I implemented a structure of two integer.

```
typedef struct s_fdf
{
       int z;
       int color;
}      t_fdf;
```

But before parsing we have to know how much space we have to allocate, se like first thing I open the file, get how many line there is in the file and then how many points.
Then I reopen the file and parse it.
