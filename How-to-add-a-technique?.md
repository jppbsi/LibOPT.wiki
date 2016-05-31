If you want to add another optimization technique not implemented here, you can follow the steps below:  
1. Define a directive corresponding to your technique in **opt.h** (e.g. _PSO_ = 1 concerning Particle Swarm Optimization).  Suppose we want to add Brazilian Soccer Optimization (BSO): we just need to add the following line in **opt.h**: ``_BSO_ = X``, where X stands for a natural number not used before.  
2. If your technique does need a different structure not implemented in LibOPT, you must do the following:
   * All structures are implemented in **include/common.h**. Therefore, you should work on there first.  
   * At structure **Agent**, add your desired parameters. For instance, suppose BSO needs a player's strength for each decision variable: we need to add the following line:  

```C
typedef struct Agent_{
  int n; /* number of decision variables */  
  double *x; /* position */  
  double *v; /* velocity */  
  double f; /* fitness value */  
  ...  
  double *strength; /* your new line of code */
}Agent;
```

   * At structure **SearchSpace**, add your desired parameters. For instance, suppose BSO uses an additional variable that encodes the quality of the grass during the match: we need to add the following line:  

```C
typedef struct SearchSpace_{
  int m; /* number of agents (solutions) */
  Agent **a; /* array of pointers to agents */
  ...  
  double grass_quality; /* your new line of code */
}SearchSpace;
```  

   * Now, we should move to **src/common.c**. There, you must allocate and deallocate your new variables as follows:
     * At function **CreateAgent**, you should add one more switch case command in order to allocate your new variable, as well as to initialize it:

```C
/* It creates an agent
Parameters:
n: number of decision variables
opt_id: identifier of the optimization technique */
Agent *CreateAgent(int n, int opt_id){
    if((n < 1) || opt_id < 1){
        fprintf(stderr,"\nInvalid parameters @CreateAgent.\n");
        return NULL;
    }
    
    Agent *a = NULL;
    a = (Agent *)malloc(sizeof(Agent));
    a->v = NULL;
    a->strength = NULL; /* >>> NEW LINE HERE <<< */

    switch (opt_id){
        case _PSO_:
            a->v = (double *)malloc(n*sizeof(double));
            break;
        ...
        case _BSO_: /* >>> NEW CASE HERE <<< */
            a->strength = (double *)malloc(n*sizeof(double));
            break;
        default:
            free(a);
            fprintf(stderr,"\nInvalid optimization identifier @CreateAgent\n");
            return NULL;
    }
    
    a->x = (double *)malloc(n*sizeof(double));
    
    return a;
}
```  

   * At function **DestroyAgent**, you should deallocate your new variable:

```C
/* It deallocates an agent
Parameters:
a: agent to be deallocated */
void DestroyAgent(Agent *a){
    if(!a){
        fprintf(stderr,"\nAgent not allocated @DestroyAgent.\n");
        exit(-1);
    }
    
    if(a->x); free(a->x);
    if(a->v); free(a->v);
    if(a->strength); free(a->strength); /* >>> NEW LINE HERE <<< */
    
    free(a);
}
```
     * At function **CreateSearchSpace**, you should add one more switch case command in order to allocate your new variable, as well as to initialize it:

/* It defines the search space */
typedef struct SearchSpace_{
    int m; /* number of agents (solutions) */
    int n; /* number of decision variables */
    Agent **a; /* array of pointers to agents */
}SearchSpace;
