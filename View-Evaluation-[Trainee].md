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
	
## Jobs to be Done:
	
	* On clicking status in status column in the Grid
        * Navigate to view Evaluation   
        * Prepare Link and Route for Status(Completed)
      
## Implementation Plan:
1. Import Link	from react-router-dom
2. Prepare link and set attribute `<Link to='/ViewEvaluationSheet'/>`
3. On clicking  **Completed** Link in status column
4. It navigates to ViewEvaluationSheet[Trainee],depend on status 
5. Status 
     Example: * Completed
              * Yet To Evaluate
              * In Progress
6. In ViewEvaluationSheet[Trainee], which show the evaluated sheet with score and maximum score for each question.

## Sequence Diagram:
![onClick](http://www.plantuml.com/plantuml/png/bLFDRXCn4BxxAKQz52GQ1DmYBIfgIea4eYA0XCJ5jITP4_yidd6IlZrsd2LX4n78OREolv-PRsQlYMNav2m4VsEDMivOSgBtnY-5a9RXgy7rxKhQ9Da43pV1TS6ZvudH7qBo30BgRuYyUZqucM5S6OLZqE4EUI9P3gW3O55uip61xcDWL8nw30ladZIu-ujV5uCpXEVSXlnpnCAuhuWnS8k-n_MdfoHdIIaaWYj8dPQCKF96M1jkeKG2yyo5Y9HJFd16ImWK7CBIU0rX3dDfR8huBvvlApHxViAV2OctPDG2lHPD4_CVngOHn-tTHQDXdCKbKMaHT2dnuyCFL5mhfMtvtptSRgJhB8xpwomzg90YrVCg6A8eOaNq2s7CeXD3dPMFU_IpFHQarr0tiKPJV4KX7lUNfV93bTqrVW5KMJOlC1ZVYwXWa_F21qQ8Pj5oZl1Oft87tRmObPstoAZBpSlHDsJu7A0oQ_ElHbDV9h28IBJzRARpNgrfuBV0YOZV6SeDFsRtBb7xvFBv0GJrh4NaowTYXyhuu-jCdNAEoLe0BrTcaM-s0L8RrjkfOOy7AeGQAQaGAyx9ZN79xKxc8G9ArK9PbLBbI9Jj-xEZGGRYtBT_CE-B0VUYZ8aEntJ2ByUxp_T_p3Ans_7Wb9FNGbpdPt9M_080)
