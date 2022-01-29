# Dynamics.js

This file contains code responsible for the math and keeping track of all the components and reactions, and adding and deleting those. 
It also creates the board. 
## Classes
* Component
* Reaction

### Component
#### constructor
#### methods
* rxsum
* getcx0
* setcx0

#### properties
* componentLocation
* componentName
* color
* cx0
* rx
* rxreactionids
* id
* cx


## Functions
* addPlot
* componentdiv
* createandstorecomponent
* createreaction
* deletecomponent
* deletereaction
* dynode
* getRandomInt
* newreactionDiv
* righthandside

### addPlot
### componentdiv
### createandstorecomponent
### createreaction
### deletecomponent
### deletereaction
### dynode
`function dynode(components, interval, steps)`
This function takes an array of components. a time interval, and a number for the amount of datapoints to calculate in that interval. 
It returns the one dimensional array time, all the x values. the second thing it returns is the array results, the y values in the form `[[ca, ...],[cb, ]]`. It increments the value of the runcounter when it runs. 

It gets the initial values from the components.cx0.Y(), the position of the glider. 
It then calls JSX graph rk4 solver. `let data = JXG.Math.Numerics.rungeKutta('rk4', cx0, interval, steps, righthandside);`



### getRandomInt
`function getRandomInt(min, max)`
 The maximum is exclusive and the minimum is inclusive.
### newreactionDiv
### righthandside
`function righthandside(t, cx)`
this is the function solved in the dynode function. t is the independent variable, cx an array of the same dimensions as the component array. 
For each component in componentarray it sets the component.cx to the cx from the array in the args, then calls the rxsum functions for that component. After that each components updated cx is stored in a new array and returned. 

## Other
* board
* calctracker
* componentArray
* componentidmap
* currentresult
* interval
* plotmap
* reactionArray
* reactionidmap
* runcounter
* steps
* tf

### board
const board stores the JSXGraph board.
### calctracker
### componentArray
this array stores every component. Components are added to this in the createandstorecomponent function
### componentidmap
Type: Map. key: the componentID value: the component
### currentresult
### interval
### plotmap
### reactionArray
### reactionidmap
### runcounter
### steps
### tf

# Batch.js

This file sets up some default components and reactions, 

