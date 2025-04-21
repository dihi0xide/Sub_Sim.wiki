# Introduction

This wiki page serves as an introduction to to sub sim and how to create and simulate a basic sub.

Place the sub_sim folder into the folder where you will be writing code (PIP module come soon). Additionally pybullet is needed.  Then import it with:

```
import pybullet as p
import pybullet_data

from sum_sim.vehicle import vehicle
from sum_sim.motor import motor
```

Sub sim requires the definition of a number of self explanatory variables.

```
WATER_DENSITY = 1000    # kg/m^3 (density of water)
GRAVITY = -9.81         # Gravity
DRAG_COEFFICIENT = 0.5  # Adjust for resistance
```