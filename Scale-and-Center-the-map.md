To scale our map to be viewed completely on the window, we have to calculate the scale factor. The scale factor is the relation between the sizes of the window and the map ones. We decide to make it smaller, so we divide by 2, and use the minor since the opposite would cause problems with the code.

`scale_factor = ft_min((screen_width / map_width / 2), (screen_height / map_height / 2))`

With this value we can center the map with respect to the window:

`x' = x + (screen_width / 2)`

`y' = y + ((screen_height + (map_height * scale_factor)) / 2)`