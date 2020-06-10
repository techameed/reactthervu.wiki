## Problem Statement:
   To view Subcourse, Evaluator along with status of Evaluation Sheet of respective trainee
	
## Event : Onload View Evaluation

### possibilities: 
    1. Grid contains data

## Jobs to be Done:

* Get Subcourse, Evaluator name for respective trainee from Database  
* Display status of evaluation sheet 

## Implementation:
    
1. Import Grid from control folders
2. In state, maintains subcourses and evaluator in data object
3. Create Configuration  for Grid as 'Config' object
4. In componentDidMount(),
	* Get Subcourses and Evaluator from Database through Axious Get call
	* If request is successful, get the data in state from response 
	   * Set the Subcourses in state as  data.subcourses
	   * Set the Evaluator in state as  data.evaluator
	* If request is failed, error is catched and displayed
5. In render(), 
	* Pass the Config and data object to Grid component

###  Sequence Diagram:

![onload](![onloadViewEvaluationSheet](https://user-images.githubusercontent.com/63391496/84248683-66809b00-ab27-11ea-8896-d1fb8aae7ac7.png))

### possibilities: 
	1. Empty Grid

## Jobs to be Done:
	
	* Display Subcourse, Evaluator, status field in Grid
	
## Implementation Plan:
	
	1. Display a message "No Data to display" 

	
## Event : OnClick status in Status column	

	

