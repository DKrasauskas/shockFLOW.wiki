## Stability

For the current implementation, the maximum allowable temperature range is:

T_min = 0.367
T_max = 1.632

T_ref = 0.697954

In practice, this means, if the reference temperature is set as: T_ref = 300K, the temperature ranges within the solver operates should be:

157K <-> 700K

It is also important to realize that at higher temperatures chemical changes as well as changing specific heats will not be captured, nor complex ionizations will not be captured.

The solver is *guaranteed* to remain stable in this temperature range, provided the Mach number remains within specified limits. 

> **Note:** The solver may be able to represent temperatures outside of this range. However, the errors in higher order moments (Pressure Tensor, Heat Flux tensor) will be high. Also, without Debug Mode enabled, this could result in nonphysical flow behavior and loss of numerical stability resulting in the solver performance dropping dramatically. 