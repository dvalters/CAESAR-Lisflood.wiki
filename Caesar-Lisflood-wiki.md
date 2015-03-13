Welcome to the caesar-lisflood wiki!

This wiki lists the modifications I made to the caesar-lisflood model during my phd project. In the interest of reproducible experiments, all the code is freely available to download to anyone who wishes to reproduce my data. 

## Modifications:

**January 2015**
* Bedrock erosion. Calculates bedrock incision based on the simple stream power law of excess shear stress above a given erosion threshold.
```c#
// New bedrock erosion version - DAV
double p_b = 1.5; // detach capacity exponent from CHILD
double amount = 0; // amount of erosion into bedrock
amount = Math.Pow(tau - bedrock_erosion_threshold, p_b) 
  * time_factor * mult_factor * 0.000000317;
bedrock[x, y] -= amount;
```
