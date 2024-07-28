---
**DATE**: 7/28/2024  
**TIME**: 1 PM  
**DURATION**: 1 Hour  
**ATTENDANCE**: Guanqiao Huang, Jiyun Hao, Xuanqiao Zhang  

In week 1, we organized the first meeting to discuss the project initiation, the design of our system and the collaboration.

### Discussion Points
- **Person Recognition:** Initially, we planned to distinguish body size and position the camera in the corner of the ceiling. This setup allows the camera to cover all the switches and faucets. However, we realized it might be challenging for the model to recognize individuals with similar body sizes. Therefore, we decided to use face recognition instead.
- **Computer Vision Techniques:** We considered using TensorFlow Lite or RoboFlow, which is light models that widely used on Raspberry Pi for face detection.
- **Low Power Consumption:** We noted that keeping all cameras and sensors on continuously could lead to electricity waste. Hence, we decided to use Passive Infrared Sensors (PIR) to detect motion. Once motion is detected, the sensors or cameras will activate.
- **Database Selection:** We identified various databases suitable for a smart home system. Potential choices include MySQL, MongoDB, or PostgreSQL.
- **User Access:** We plan to use Google Cloud or AWS, allowing users to access their data anytime.

### Questions and Challenges
- **Smartphone Detection:** According to the project description, the sensor needs to recognize when a user approaches with their phone. If we use Bluetooth, users would need to open the app and connect to the sensor every time they need to use a light or faucet. This process could be cumbersome. Users might prefer to let the camera recognize them as they move around without using their phones.
- **Usage Calculation:** We encountered another issue: when multiple people are using electricity simultaneously (e.g., someone using a computer in their room, someone with the light on, someone with the light off), the electricity meter calculates total consumption for everyone. The specific usage of each person's appliances remains unclear, and power consumption varies by device. How can we determine each person's exact electricity usage? Furthermore, if our system detects usage through switches (e.g., detecting when someone turns on a light switch to start calculating the cost), how should we recognize when someone plugs in an electric kettle to a socket, and how should we calculate its power consumption? Additionally, if someone turns on the air conditioner for heating but others feel comfortable and do not want to use it, should the cost be shared among everyone? If not, should we add a function to ensure that only the person who turns on the air conditioner is charged for its usage?

### Division of Labor
Based on our team members' previous work experience and coursework, we temporary plan the following initial division of labor:
- **Xuanqiao Zhang:** Mobile application development
- **Jiyun Hao:** Raspberry Pi development
- **Guanqiao Huang:** Database development
---
