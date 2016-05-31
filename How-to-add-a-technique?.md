If you want to add another optimization technique not implemented here, you can follow the steps below:  
1. Define a directive corresponding to your technique in **opt.h** (e.g. _PSO_ = 1 concerning Particle Swarm Optimization).  
2. If your technique does need a different structure not implemented in LibOPT, you must do the following:  
    * All structures are implemented in **include/common.h**. Therefore, you should work on there.  
    * s