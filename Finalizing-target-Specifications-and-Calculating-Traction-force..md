### Finalising the host car and Target specifications.

In our case, we are going to focus on the conversion of an urban Scooter with an internal combustion engine into a fully electric vehicle. The model of choice will be the **Honda Activa**, with the main parameters defined in the table below:

| Engine                              | Fan Cooled, 4 Stroke, 100cc SI Engine |
|-------------------------------------|-------------------------------------|
| Maximum torque [Nm]                 | 8.79 Nm                               |
| Engine speed @ maximum torque [rpm] | 4500                                |
| Maximum power [HP]                  | 7.6                                 |
|Maximum power [Kw]                   | 5.73                                |
| Engine speed @ maximum power [rpm]  | 8000                                |
| Transmission type                   | Automatic, CVT                      |
| tyre symbol                         | 90/90 R 10                         |
| Vehicle mass (kerb) [kg]            | 107                               |
| Aerodynamic drag, Cd [-]            | 0.52 (Assumed)                      |
| Frontal area, A [m2]                | 0.46                                |
| Top speed [kph]                     | 80                                 |
| Acceleration time 0-100 kph [s]     | 22 s                             |

Data Collected from [www.honda2wheelersindia.com](https://www.honda2wheelersindia.com/activa6g/specifications)

**The high-level requirements of the electric vehicle are to have the same (or better) dynamic performance compared with the internal combustion engine version.**

Based on the analysis of the current EV market and the performance parameters of the base vehicle (internal combustion engine, Honda Activa 6g), 

We are now going to summarise the high-level requirements of our electric vehicle conversion.

### Battery

- **Nominal voltage [V]** : 48,
- **Chemistry** : Lithium-ion,

### Powertrain	

- **Electric motor type** : Permanent magner/Synchronous (BLDC motor),
- **VehicleRange [km]** : 100,
- **Top speed [kph]** : 90,
- **Time 0-100 kph [s]** : 20,
- **Kerb weight [kg]** : 110,

>The Above specs will also act as our final motor specs, all the battery calculation and energy consumption will be based on this.

In order to achieve the required performance similar to the internal combustion engine version, the electric vehicle will be Hub wheel drive, with a drive unit on the rear axle.

---
## Next step is to calculate the Traction Force

**One key requirement of our battery electric vehicle conversion is to reach 100 kph from standstill in 15 seconds.** (in order to compete with the ICE version)

From this requirement, knowing the vehicle weight, we can calculate what is the total traction force and torque. Also, we can check if the wheel (tire) friction can sustain the required traction force.

**The input data in our calculation is:**

| Parameters                                                               | Value      |
|--------------------------------------------------------------------------|------------|
| Vehicle total weight (vehicle kerb weight x mass factor + driver weight**) | 180 kg    |
| Vehicle initial speed                                                    | 0 kph      |
| Vehicle final speed                                                      | 100 kph    |
| Vehicle initial time                                                     | 0 s        |
| Vehicle final time                                                       | 20 s       |
| Tire radius*                                                             | 0.227 m    |
| Tire friction coefficient                                                | 1.0        |
| Gravitational acceleration                                               | 9.81 m/s^2 |

*Visit [tiresize.com](https://tiresize.com/tyre-size-calculator/) to get the Tyre Radius. All you need to do is visit the website and enter the Tyre symbol that we found out in the above table.
** Driver weight considered as 80 kg
Vehicle acceleration times from [Bikedheko.com](https://www.bikedekho.com/honda/activa-125/specifications)

>Note: Make sure you calculate in mm and convert it to meters for calculation.

According to Newton’s second law of motion:

![CodeCogsEqn (12).png](https://demo.pflms.com/markdown_attachments/1802/sqQyH7YK-htHXQthJ9uOPg)*(1)*

From (1) we can write the equation of the required traction force on Dry Concrete/Asphalt as:


![CodeCogsEqn (13).png](https://demo.pflms.com/markdown_attachments/1803/I9M8wIyFBHVLE4Hc4mX1sg)*(2)*

where:

- Ft [N] – total traction force
- mv [kg] – total vehicle mass
- vf [m/s] – final speed
- vi [m/s]– initial speed
- tf [s] – final time
- ti [s] – initial time


Replacing the input data into equation (2), gives the total traction force required to achieve 0-100 kph in 20 s:



![Total traction force.png](https://www.pupilfirst.school/markdown_attachments/3230/3uf4QnXMU5itfk_v98Ni6w)


The total required traction torque can be calculated as:

![CodeCogsEqn (15).png](https://demo.pflms.com/markdown_attachments/1805/vWDZjoC8fs53o21DaqvKGA)*(3)*

where:

- Tt [N] – total traction torque
- rw [m] – wheel radius

Replacing the input data into equation (3), gives the total traction torque required to achieve 0-100 kph in 20 s:



![png (1).png](https://www.pupilfirst.school/markdown_attachments/3229/DFLKQXTD4Cn27USAgUTnuA)

In terms of friction, we can calculate the available friction force as:


![CodeCogsEqn (17).png](https://demo.pflms.com/markdown_attachments/1807/IumR6UmX8DCZHjUCZO9r5w)*(4)*

where:

- Ff [N] – friction force
- Gv [N] – vehicle weight
- g [m/s2] – gravitational acceleration
- μf [-] – friction coefficient (wheel-road)

Replacing the input data into equation (4), gives the available friction force:


![Total friction force.png](https://www.pupilfirst.school/markdown_attachments/3231/VYO4ixV5LYWGvQh_2FAXTA)


Since the available friction force is bigger than the total traction force, assuming that there is no slip between the wheels and road, the total traction force can be applied at the wheels in order to achieve the 0-100 kph acceleration time.

By these calculations we can finalize the required torque and go ahead in selecting appropriate motors.

>In the next chapter, we are going to focus on the energy consumption of the vehicle over a standard homologation cycle. This will serve as a basis for the design of the battery.