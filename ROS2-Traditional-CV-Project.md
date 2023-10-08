https://www.youtube.com/watch?v=NApYP_5wlKY


https://www.youtube.com/watch?v=Rfj40xW9q6w&t=541s


First colcon build

```
colcon build --symlink-install
```

You will now have an ```install``` folder.

Now you have to move images to the appropriate folder for the code to work

Find images in 

```
<ws>/src/demo_cv/src/images 
```

to 

```
<ws>/install/demo_cv/share/demo_cv/images
```

Now you can run nodes

```
ros2 run demo_cv image_publisher 
```
and


```
ros2 run demo_cv traditional_cv 
```
