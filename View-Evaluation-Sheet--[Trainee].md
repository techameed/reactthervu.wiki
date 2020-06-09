## Problem Statement:
   To view Subcourse, Evaluator along with status of Evaluation Sheet of respective trainee
	
## Event : Onload View Evaluation Sheet

### possibilities: 
    1.Grid contains data

## Jobs to be Done:

* Get Subcourse, Evaluator name for respective trainee from Database  
* Display status of evaluation sheet 

## Implementation:
    
1. Import Grid from control folders
2. In state, maintains subcourses and evaluator in data object
3. Create Configuration  for Grid as 'Config' object
4. Create data object to pass in the grid component 
5. In componentDidMount(),
	* Get Subcourses and Evaluator from Database through Axious Get call
	* Set the Subcourses in 
	

