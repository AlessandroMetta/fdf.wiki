To scale our map to be viewed completely on the window, we have simply find the minor scale factor. The scale factor are the division between the a size of the window and the map ones.

`scale_factor = ft_min((screen_width / map_width / 2), (screen_height / map_height / 2))`

With this value, to center the map with respect to the window:

`x' = x + (screen_width / 2)`

`y' = y + ((screen_height + (map_height * scale_factor)) / 2)`