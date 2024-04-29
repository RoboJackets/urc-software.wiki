This page talks about coding best practices (according to RoboNav). This is what is expected _before_ your code can be merged into the `master` branch! As our codebase grows, it's important that it is well-documented and easy to use by others. What does that mean? First, your functions should be commented. We generally put function comments in header (these end in `.hpp`) files. Here's a good example:

```cpp
/**
  * @brief Calculate the intersection of a line segment and a circle.
  * The derivation of the formula can be visualized here: https://www.desmos.com/calculator/vatao173by.
  * This assumes that the circle is centered at the robot's pose and both points are in the robot frame.
  * @param a The first point of the line segment in the robot frame
  * @param b The second point of the line segment in the robot frame
  * @param r The radius of the circle
  */
geometry_msgs::msg::Point circleSegmentIntersection(const geometry_msgs::msg::Point & a, 
    const geometry_msgs::msg::Point & b, double r);
```
Each comment begins with a `@brief` which summarizes the utility of the function. What is it used for? If it requires some hardcore math, how does it work? And perhaps more importantly, it states any assumptions that are made. 

> Note how this comment states clearly that the points `a` and `b` are in the robot's reference frame. **This is super important!**

The `@brief` tag is followed by a `@param` tag for each argument describing what it is.