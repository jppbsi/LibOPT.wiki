If you want to add another optimization technique not implemented here, you can follow the steps below:  
1. Define a directive corresponding to your technique in **opt.h** (e.g. _PSO_ = 1 concerning Particle Swarm Optimization).  Suppose we want to add Brazilian Soccer Optimization (BSO): we just need to add the following line in **opt.h**: ``_BSO_ = X``, where X stands for a natural number not used before.  
2. If your technique does need a different structure not implemented in LibOPT, you must do the following:
   * All structures are implemented in **include/common.h**. Therefore, you should work on there first.  
   * At structure **Agent**, add your desired parameters. For instance, suppose BSO needs a player's strength: we need to add the following line:  

```C
typedef struct Agent_{
  int n; /* number of decision variables */  
  double *x; /* position */  
  double *v; /* velocity */  
  double f; /* fitness value */  
  ...  
  double strength; /* your new line of code */
}Agent;
```

   * At structure **SearchSpace**, add your desired parameters. For instance, suppose BSO uses an additional variable that encodes the quality of the grass during the match: we need to add the following line:  

```C
typedef struct SearchSpace_{
  int m; /* number of agents (solutions) */
  Agent *a; /* array of agents */
  ...  
  double grass_quality; /* your new line of code */
}SearchSpace;
```  