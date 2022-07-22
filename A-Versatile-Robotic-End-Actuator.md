## Demonstration Video (Click to Play) 

[![Demonstration Video of Robotic Actuator](https://img.youtube.com/vi/waDG-JWzCfU/0.jpg)](https://www.youtube.com/watch?v=waDG-JWzCfU)

## Fly-Through Videos (Click to Play)


| | | |
|-|-|-|
|[![Demonstration Video of Robotic Actuator](https://img.youtube.com/vi/6SOCoPpx5d4/0.jpg)](https://www.youtube.com/watch?v=6SOCoPpx5d4)|[![Demonstration Video of Robotic Actuator](https://img.youtube.com/vi/lXHCQ28MPKY/0.jpg)](https://www.youtube.com/watch?v=lXHCQ28MPKY)|[![Demonstration Video of Robotic Actuator](https://img.youtube.com/vi/2JxnCmN5SNg/0.jpg)](https://www.youtube.com/watch?v=2JxnCmN5SNg)|

## Appendix A: List of Supported Grips

| | | |
|-|-|-|
<img src="https://github.com/janakagoon/kisa/blob/main/misc/images/robot-cat-tree-small.png?raw=true" height="150"> |<img src="https://github.com/janakagoon/kisa/blob/main/misc/images/robot-supermarket-small.png?raw=true" height="150"> |<img src="https://github.com/janakagoon/kisa/blob/main/misc/images/robot-kitchen-small.png?raw=true" height="150"> |

Cutkosky and Wright (1986b) studied various hand grasps used by technicians in a machine shop. Based on their observations they generated a taxonomy for human grips. They identified 16 grasps used in such a work environment.

We have listed these below and noted whether or not they can be performed by the robotic actuator (RA). 

Terms:
* Prehensile: Grabbing with fingers.
* Non-prehensile: Involves no grabbing.
* Prismatic: Grabbing like a cylinder.
* Circular: Grabbing like a ball.
* Power: Grip formed by the inner surfaces of the fingers and palm.
* Precision: the grip is formed by the fingertips.

<small>The illustrations of the graphs are taken from "Human Grasp Choices and Robotic Grasp Analysis" by Cutkosky and Howe. Copyright belongs to the original owner M. J. Dowling and Robotics Institute, Carnegie-Mellon University</small>

| Grasp | Illustration | Type | Can it be performed by the Actuator? | RA Image |
| :--- | :--- | :--- | :--- | :--- |
| Heavy Wrap - Large Diameter |![](https://raw.githubusercontent.com/janakagoon/kisa/main/misc/grips/illustrations/1%20-%20Heavy%20Wrap%20-%20Large%20Diameter.png?raw=true)| Power, Prehensile, Prismatic | Yes | ![](https://raw.githubusercontent.com/janakagoon/kisa/main/misc/grips/images/1%20-%20Heavy%20Wrap%20-%20Large%20Diameter.png)|
| Heavy Wrap - Small Diameter |![](https://github.com/janakagoon/kisa/blob/main/misc/grips/illustrations/2%20-%20Heavy%20Wrap%20-%20Small%20Diameter.png?raw=true)| Power, Prehensile, Prismatic | No | |
| Medium Wrap |![](https://github.com/janakagoon/kisa/blob/main/misc/grips/illustrations/3%20-%20Medium%20Wrap.png?raw=true)| Power, Prehensile, Prismatic | No | |
| Abducted Thumb |![](https://github.com/janakagoon/kisa/blob/main/misc/grips/illustrations/4%20-%20Abducted%20Thumb.png?raw=true)| Power, Prehensile, Prismatic | No | |
| Light Tool |![](https://github.com/janakagoon/kisa/blob/main/misc/grips/illustrations/5%20-%20Light%20Tool.png?raw=true)| Power, Prehensile, Prismatic | Yes | ![](https://raw.githubusercontent.com/janakagoon/kisa/main/misc/grips/images/5%20-%20Light%20Tool.png) |
| Thumb-4 Finger |![](https://github.com/janakagoon/kisa/blob/main/misc/grips/illustrations/6%20-%20Thumb-4%20Fingers.png?raw=true)| Precision, Prismatic | No | |
| Thumb-3 Finger |![](https://github.com/janakagoon/kisa/blob/main/misc/grips/illustrations/7%20-%20Thumb-3%20Fingers.png?raw=true)| Precision, Prismatic | No | |
| Thumb-2 Finger |![](https://github.com/janakagoon/kisa/blob/main/misc/grips/illustrations/8%20-%20Thumb-2%20Fingers.png?raw=true)| Precision, Prismatic| Yes | ![](https://github.com/janakagoon/kisa/blob/main/misc/grips/images/8%20-%20Thumb-2%20Fingers.png?raw=true) |
| Thumb-Index Finger |![](https://github.com/janakagoon/kisa/blob/main/misc/grips/illustrations/9%20-%20Thumb-Index%20Finger.png?raw=true)| Precision, Prismatic | Yes | ![](https://github.com/janakagoon/kisa/blob/main/misc/grips/images/9%20-%20Thumb-Index%20Finger.png?raw=true) |
| Power-Disk |![](https://github.com/janakagoon/kisa/blob/main/misc/grips/illustrations/10%20-%20Power%20Disk.png?raw=true)| Power, Circular | Yes | ![](https://github.com/janakagoon/kisa/blob/main/misc/grips/images/10%20-%20Power%20Disk.png?raw=true) |
| Power Sphere |![](https://github.com/janakagoon/kisa/blob/main/misc/grips/illustrations/11%20-%20Power%20Sphere%20.png?raw=true)| Power, Circular | Yes | Same as Power-Disk, except with more flex on the end joint. |
| Precision Disk |![](https://github.com/janakagoon/kisa/blob/main/misc/grips/illustrations/12%20-%20Precision%20Disk.png?raw=true)| Precision, Circular | Yes | ![](https://github.com/janakagoon/kisa/blob/main/misc/grips/images/12%20-%20Precision%20Disk.png?raw=true) |
| Precision Sphere |![](https://github.com/janakagoon/kisa/blob/main/misc/grips/illustrations/13%20-%20Precision%20Sphere.png?raw=true)| Precision, Circular | Yes | Similar to Precision disk, but joints are more closed. |
| Tripod |![](https://github.com/janakagoon/kisa/blob/main/misc/grips/illustrations/14%20-%20Tripod.png?raw=true)| Precision, Circular | Yes | ![](https://github.com/janakagoon/kisa/blob/main/misc/grips/images/14%20-%20Tripod.png?raw=true) |
| Platform |![](https://github.com/janakagoon/kisa/blob/main/misc/grips/illustrations/15%20-%20Platform.png?raw=true)| Power, Non-Prehensile | Yes |  ![](https://github.com/janakagoon/kisa/blob/main/misc/grips/images/15%20-%20Platform.png?raw=true)|
| Lateral Pinch |![](https://github.com/janakagoon/kisa/blob/main/misc/grips/illustrations/16%20-%20Lateral%20Pinch.png?raw=true)| Power, Prehensile, Prismatic | No | |

## Appendix B: Solution To The QR-Code Based Optical Configuration Detection Problem.

Optical configuration detection consists of three steps:

1. Detecting all the observable QR codes in a video frame.
2. Calculating the position of each QR code in the World coordinate system.
3. Solving for the joint flex angles of the hand, using position of the QR codes obtained in step 2.

Step 1 There are cloud services that use Machine Learning models to accomplish rapid and accurate detection of QR codes in a video feed. The output of these will be the bounding box of each QR code detected in the video frame.

![](https://github.com/janakagoon/kisa/blob/main/misc/images/QR-code-annotation.png?raw=true)

Step 2 is achieved by solving the Camera Equation below, using the results of Step 1.

![](https://github.com/janakagoon/kisa/blob/main/misc/images/camera-equation.png?raw=true)

where:
* `(u, v)` is the location of the QR code in the video frame.
* `f_x`, `f_y` are the focal lengths of the camera.
* `u_0` and `v_0` and camera distortion parameters which can be obtained by the manufacturer.
* `s`  is a scaling factor in the image, which would be known, form the camera zoom setting.
* The `[r_ij]` matrix is the camera's rotation matrix and `(t_i)` vector is the camera's translation vector from the World coordinate system's origin. These can be measured directly. If the camera is fixed on the workbench, these will be static.
* `(x,y,z)` are the coordinates of the QR code in the world coordinate system. Solving this equation will yield a line in the World coordinate system. The line will pass through the camera.

The location of the QR code on this line can be obtained by calculating the distance of the QR code from the camera. This distance can be obtained by comparing the apparent width of the QR code in the image against the actual width, which is known.

Step 3: Once the location of a sufficient number of QR codes are obtained, we can solve for the configuration of the hand as follows.

![](https://github.com/janakagoon/kisa/blob/main/misc/images/index-finger-vectors-and-angles.png?raw=true)

Let's say we are trying to figure out the configuration of the index finger.

With reference to the figure above, this configuration is fully described by:

* The rotation of the wrist around to the y-axis in the world coordinate system: `THETA_wrist`,
* The rotation of the wrist around to the x-axis in the world coordinate system: 'PHI_wrist`, 
* How much the finger has spread out form the straight position:  `THETA_index_rot`
* The flex of the first joint of the index finger. This is the joint that connects it to the palm. `THETA_index_base`
* The flex of the middle joint, from the straight position relative to the previous segment. When the middle segment is parallel to the base segment this angle is zero.:  `THETA_index_middle`:
* The flex of joint closest to the tip: `THETA_index_tip`

To fully describe the configuration of the index finger, we need to solve for these six angles.

Now let us derive the positions of all the QR codes - whose locations are known in the World coordinate system - in terms of the angles and vectors described above.

For simplicity, let's assume the QR codes are located at the following locations:

* The QR code at the center of the wrist: `Q_wrist`
* The QR code at the point where the palm meets the finger, around which it rotates when spreading in and out: `Q_index_rot`
* The QR code at the base joint of the index finger: `Q_index_base`
* The QR code where the base segment meets the middle segment: `Q_index_middle`
* The QR code at where the middle segment meets the tip segment: `Q_index_tip`
* The QR code at the end of the tip segment: `Q_index_end`

Additionally the following 5 quantities are known from the dimensions of the hand.

* The vector from the center of the wrist `Q_wrist` to the center of rotation of the spread motion `Q_index_rot`:  `R^prime _wrist_to_rot`
* The vector from the center of rotation of the spread motion `Q_index_rot`, to the point to the base joint `Q_index_base`: `R^prime _rot_to_base`
* The length of the first base segment: `|R_base_to_middle|`
* The length of the middle finger segment: `|R_middle_to_tip|`
* The length of the tip finger segment: `|R_tip to end|`

Now we form the following equations which establishes a relationship between the above known quantities and the 6 unknown angles we need to solve for. 

Here R(PHI, THETA, RHO) is the rotation matrix that will rotate any vector around the x axis by PHI , around the y axis by THETA and around the z axis by RHO.

![](https://github.com/janakagoon/kisa/blob/main/misc/images/qr-code-solution-equations.png?raw=true)

As we have six equations with six scalar unknowns, the above equations will yield the configuration of the wrist and the index fingers.

These can be solved using one of many numerical linear algebra libraries that are available. 



