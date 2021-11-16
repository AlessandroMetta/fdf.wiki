`mlx_init()`: create the connection to the 'graphic interface' and returns address of it.

`mlx_new_window(void *CONNECTION_ID, int WIDTH, int HEIGHT, char *NAME)`: open a window of the set width and height, setting the specified name to it. It returns the address.

`mlx_new_image(void *CONNECTION_ID, int WIDTH, int HEIGHT)`: create an image, that will be than printed on the screen. It returns the address.

`mlx_put_image_to_window(void *CONNECTION_ID, void *WINDOW_ID, void *IMAGE_ID, int ORIGIN_X, int ORIGIN_Y)`: this will put the image on the specified window.

`mlx_loop(void *CONNECTION_ID)`: it keeps the connection works. without this, the window will be destroyed.
For a correct close of the program:
* clean the memory
* destroy the window with `mlx_destroy_window(void *CONNECTION_ID, void *WINDOW_ID)`
* `exit(0)`
