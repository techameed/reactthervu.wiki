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

## Sequence Diagram:

![onload](http://www.plantuml.com/plantuml/png/ZLJ1Jjmm4BtdAzvjBqk5Ueoq5NIXg19Kg2lrGZaOPxBhujXRUmoeY7-laqcp6qJOMehjp7ipxyLMvYIo2fmQ2--iLzKFGu_d3yecnSQxrOQ8Ys8SnD4dl8gKk5B6SNvGALQ8IM-W8bRfJliK8isnxDQ8J5cnOdgZw4Km5Kei0sLStfRUrMQTWd2WN8Lh5IFMEn3-xXTfBfndGZ3h3SFN_se9fSGDVZeyjvFsDZNkcsged0tsucpUOetQRerRBpjAEOjxS4RlL3HQiBvicmCyTpDGMtfQcJzK7d_uU3plWqnFV6hDEfVJv9Z2J92NFB_ahMIFNFM7ueEK7vlQeL9eqjNWQyhPjBTttPtgzYg4-TgRsiTC56h98P6411URboPosSlTo3ho3AH8vvNXhphNGArif3bsy9XuQTmzIkoaPDWS5ZdqMcETNObWS_fChEyDhQpzhFHz2UzQCmC-7DDuTok4wMiPn2Ulvk3bY5hxt1PGbb__Z4lVRBtBEMUcklB9CGhquz2FlABmO3ILgFm5yPbYDP7Q4ziAfq_6n-lWcJHJLM9DF2IDiNVqji4t9j9XjJ5mAB7Dk1P62TwG6tWIVRFaAcbDCU88QLif9kbNU3IyGNiag7Ck0iMjTtlAP2CX-ePmRrm5NwDMngP0_wFvHQXPyplzJXIvIwQgooKdws8HyfR2OZ7TFAKzyeOc6d7NGeSU8fyIk-yhYfDSFJMsAFu2)
### possibilities: 
	1. Empty Grid

## Jobs to be Done:
	
	* Display Subcourse, Evaluator, status field in Grid
	
## Implementation Plan:
	
	1. Display a message "No Data to display" 

	
## Event : OnClick status in Status column	

	

