### Add topics

First use dynamics configure to set the distance between lines (value in meters):

![image](https://github.com/MoffKalast/line_planner/assets/9977799/c0e2fbd6-d3b3-4422-b337-30e6755c3724)

Then add the Polygon publishers for the types of paths you want, they are [described in the readme](https://github.com/MoffKalast/line_planner?tab=readme-ov-file#bounding-box-to-path-helper)

![image](https://github.com/MoffKalast/line_planner/assets/9977799/43f4c688-4ae9-4572-ae21-dde7cda90e36)
--------
### Optional: Set the home point

The robot will return to this spot after it's done.

![image](https://github.com/MoffKalast/line_planner/assets/9977799/45e07d3b-e7fd-4170-b6b9-e5decd97812e)


![image](https://github.com/MoffKalast/line_planner/assets/9977799/c8b3a32f-05e8-4d9f-b20f-4ba87abfc669)

(the center of the polygon is what's used)

![image](https://github.com/MoffKalast/line_planner/assets/9977799/8d26af17-396c-40aa-9bdb-c57bf9dbf73b)

--------
### Set the area

The selected pattern will be fit into this area and sent to the planner.

![image](https://github.com/MoffKalast/line_planner/assets/9977799/8f7b5806-0cda-4f77-aa74-2fb2d96355f9)

Click and drag.

![image](https://github.com/MoffKalast/line_planner/assets/9977799/5d0f25fc-a999-4aa8-8658-6fd58367b389)

The robot will always start at the top left point, something that may not be optimal in all cases. The final leg takes it to the home point if specified.

![image](https://github.com/MoffKalast/line_planner/assets/9977799/8fb10843-f461-4f0c-9cf3-fb9024fb5d90)

