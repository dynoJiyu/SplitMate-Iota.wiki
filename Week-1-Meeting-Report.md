
---
**DATE**: 7/28/2024 1PM

**Time**: 1 Hour

**Attendence**: Guanqiao Huang, Jiyun Hao, Xuanqiao Zhang

In week 1, we have organize the first meeting to disscussed how this project start and the structure of our system.
### Discussion Point
- **Person recognition:** Initially, we plan to distinguish body size and set the camera in the corner of the ceiling. The benefit is this camera can cover all the Switches, faucets. However, we thought it might be difficult for the model to recognize those people who are in a similiar body size. Thus, we plan to use face recognization.
- **Computer Vision Techniques:** We considered using TensorFlow Lite or RoboFlow, which is lighter model that widly used in Raspberry Pi for face detection. 
- **Low Power Consumption:** We noticed that it might be electricity waste if all the camera and sensor are on. Thus, we decided to use Passive Infrared Sensors (PIR) sensor to detect motion, once detect, the sensor or the camera will work.
- **Database Selection:** We found that there are various database can be selected for smart home system. We potentially choose some databases, such as MySQL, MongoDB or PostgreSQL.
- **User access:** We plan to use Google Cloud or AWS, allowing users to access their data anytime 
### Questions and Chanllenge
- **Smart Phone Detection:** Based on the project description, we noticed that the sensor needs to recognize the phone appoach, when users bring their phone, these sensor can recognize who they are. It is confused that if we used bluetooth, everytime users need to use light or water, they need to open the app and connect to the sensor. It would be a complex step for them. If we design like this, users might just don't bring their phone and walk, let the camera to recognize them.
- **Usage Calculation:** We found another question is, if many people are using electricity simultaneously, for example, someone is using a computer in their room, someone has the light on, and someone has the light off, the electricity meter calculates the total consumption for everyone. The specific usage of each person's appliances is unclear, and the power consumption of each computer may vary. So how can we determine the exact electricity usage of each person?

Additionally, if our system detects usage through switches, such as detecting when someone turns on a light switch to start calculating the cost, how should we recognize when someone plugs in an electric kettle to a socket, and how should we calculate the power consumption?

Moreover, if someone turns on the air conditioner for heating, should the cost be distributed among everyone? 


### Division of labor
Based on our team members' previous work experience and courses taken, for now, we plan for Xuanqiao Zhang to focus more on mobile application development, Jiyun Hao to focus on Raspberry Pi development, I will focus on database development.

---