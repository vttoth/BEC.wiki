Welcome to the BEC wiki!

This BEC code accompanied our [2015 paper](https://arxiv.org/abs/1412.7152) [Phys. Rev. D 91, 044041 (2015)] on Bose stars. It is a simulation of a compact bosonic star made up of ultralight bosons forming a condensate. It is an updated version of a code base that was previously [published in 2013](https://arxiv.org/abs/1207.5249).

Animations of some simulation are available on [my Web site](https://www.vttoth.com/CMS/physics-notes/275).

If you run the code, be aware that the default settings will result in an awfully large number of files, over 100 GB in total. The run can take 12 hours or more, maybe a lot more, depending on the capabilities of the hardware.

When you run the code, it periodically reports its state. Initially, the simulation time will not appear to advance; while the initial condition is sought, the simulation is progressed in imaginary time. Once a stable initial configuration is found, the simulation switches to real-valued time and the actual run begins. This can take several hundred iterations, something like this:

```
N=     0, t=          0, E=  -0.004898, P=      4.663
N=     1, t=          0, E=  -0.005096, P=      4.876
N=     2, t=          0, E=  -0.003928, P=      4.166
N=     3, t=          0, E=  -0.003926, P=      4.166
N=     4, t=          0, E=  -0.003925, P=      4.166
N=     5, t=          0, E=  -0.003925, P=      4.166
...
N=   729, t=          0, E=  -0.005689, P=      4.265
N=   730, t=          0, E=  -0.005689, P=      4.265
N=   731, t=          0, E=  -0.005689, P=      4.265
N=   732, t=          0, E=  -0.005689, P=      4.265
N=   733, t=          0, E=  -0.005689, P=      4.265
N=   734, t=         10, E=  -0.005479, P=          4
N=   735, t=         20, E=  -0.005471, P=          4
N=   736, t=         30, E=  -0.005463, P=          4
N=   737, t=         40, E=  -0.005456, P=          4
N=   738, t=         50, E=  -0.005449, P=          4
```

For additional specific instructions, see the readme file that accompanies the archive and the comments in the code, specifically in `parameters3.h`.