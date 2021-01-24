## Step 1: Market analysis.

The entry point in the electric vehicle design is the performance parameters. In our case we are going to focus on:

- Top speed
- 0-100 kph acceleration time
- Range

In order to come up with suitable parameters, we need to study the current market of electric vehicles and also some statistical data, in the table below you can find a list of some electric vehicles in India and abroad and their main parameters.

**Why is this needed?** This makes it easier and quicker to identify trends in proven technologies in similar vehicle segments, thus helping us make decisions faster and is cost-effective.

| Vehicle           | Range [km] | Battery Type | Battery capacity [kWh] | Battery Voltage [V] | Motor Max Power [kW] | Motor Max Torque [Nm] | Motor Type | Top Speed [kph] | 0-100 kph [s] |
|-------------------|------------|--------------|------------------------|---------------------|----------------------|-----------------------|------------|-----------------|--------------------|
| Ather 450            | 75        | Li-ion       | 2.4                   | -                 | 5.4                  | -                   | BLDC.   | 75             | 7                |
| Revolt RV 400 | 150        | Li-ion       | 3.24                     | -                 | 3                   | -                  | BLDC Hub.   | 100             | 8               |
| Revolt RV 300       | 180        | Li-ion       | 2.7                     | -                 | 1.5                 | -                   | BLDC Hub.   | 80             | 15                 |
| Okinawa I-praise       | 160        | Li-ion       | 3.3                     | -                | 1                  | -                   | BLDC Hub.   | 60             | 11                |
| Okinawa lite       | 60        | Li-ion       | 1.25                     | -                | 0.250                   | -                   | BLDC.   | 25             | -               |
| Hero Electric Dash     | 60        | Li-ion       | 1.3                   | 48                   | 0.250                   | -                   | BLDC Hub.   | 25             | -                |
| okinawa Ridge plus | 100        | Li-ion       | 1.75                   | -                  | 0.800                   | -                    | BLDC Hub.   | 35              | -                  |

*Sync. (Synchronous) 

**Note**: The table data might not be up to date since vehicle manufacturers release new models with different parameters

From the vehicle models summarised in the table we can extract some trends for our electric vehicle design:

| Parameter           | Value                          |
|---------------------|--------------------------------|
| Battery chemistry   | Lithium-ion                    |
| Electric Motor type | BLDC Belt or Hub motors |
| Range               | Above 80 km                   |

Electric vehicle conversion
In our case, we are going to focus on the conversion of an urban Scooter with an internal combustion engine into a fully electric vehicle. The model of choice will be a Honda Activa, with the main parameters defined in the table below: