This page is dedicated to things we know exist but can't accurately measure.

**AMD APU Memory Bottlenecks** <br>
Background: Since AMD APU rely on system memory as graphics memory this means slow memory will affect graphic performance. <br>
Symptoms: Game is lagging but Push shows no hint of what the issue could be. Lowering graphical settings equals better frame rate but when upped, GPU load isn't significantly affected but the game still seems to be hitting an invisible bottleneck. <br>
Diagnosis: Increase and decrease memory speed in bios and see if frame rate increases/decreases. <br>
Interests: [Memory bandwidth](https://en.wikipedia.org/wiki/List_of_device_bit_rates#Dynamic_random-access_memory), [PCI Express bus bandwith](https://en.wikipedia.org/wiki/List_of_device_bit_rates#Computer_buses), [GPU-Z](https://www.techpowerup.com/gpuz/), [GPU Memory Benchmark](http://www.bealto.com/gpu-benchmarks_mem.html), [AIDA64](http://www.aida64.com/) (GPGPU Benchmark)

![Kabini](http://media.bestofmicro.com/6/P/440881/original/Kabini-diagram.png)

**Waking of sleeping disks** <br>
Causes lag only for short periods while disk is spinning up. Normally experienced at game start as a file the game needs to access might be on a sleeping disk.