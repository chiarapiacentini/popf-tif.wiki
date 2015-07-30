### Architecture external solver-planner coupling

![](http://www.dcs.kcl.ac.uk/pg/chiara/images/Coupling.jpg)

### External solver interface

To write an external solver the method needed are:

```cpp
/***
load n input files of the external solver
*/
void loadSolver(string* parameters, int n)
```

```cpp
/***
returns the list of the names V^{special} variables
*/
list<string> getParameters()
```

```cpp
/***
returns the list of the names V^{dep} variables
*/
list<string> getDependencies()
```

```cpp
/***
returns the names and the values of V^{special} variables,
given the names and the values of the V^{dep} variables
*/
map<string,double> callExternalSolver(map<string,double> initialState)
```

### Example of external solver

[AC power flow equations solver.](https://github.com/chiarapiacentini/popf-tif-ac-solver/wiki/b.-Get-started)
