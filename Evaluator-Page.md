## Problem Statement: 
To add the evaluator with  subcouse by the admin.

## Jobs to be done:
1.  Create a container Evaluator.js which uses to manage state and handle events. 
1.  Create a child component in which a text box is to be dislayed by default to enter evaluator name ,the component 
    handle parameters from the input field .
1.  Create another child component in which Course table with checkbox should be created for selecting course and 
    dropdown for selecting subcourse.
1.  Add button has to be created for adding evaluator with course/subcourse which has to be displayed like a grid with 
    edit and delete icons.

## Possibilities:
1.   No parameters are provided in the input box by default.(user has to enter the evaluator name).
1.   Parameter contains alphanumeric values anad uppercase values.
1.   If the user clicks the add button without entering evaluator name and course a popup should be displayed that 'please 
     enter the evaluator name or please enter course'.
1.   Only after the user enters the another evaluator the grid row will add another row.


## Implementation:
    ./Evaluator.js
       import required dependencies from the component
  	   //import React, { Component } from 'react';    
     Create a class based component.
	  //import Grid from '../controls/Grid.js';
          //import Form from './controls/Form.js';
          //import classes from 'Evaluator.css';
     Create a class based component
     class Evaluator extends Component {
             constructor() { 
      Initialize the state which receives the evaluators from 
       exixting evaluators.
               this.state = {
               evaluator:'',
      It receives the evaluator.
     disable button if entered values is true 
              disableAddButton: true 
     create a array that has existing evaluator names
             existingEvaluator: []; 
     If error occurs it stores in 
              errors: {}
     };

    //Validation.
             const validateEvaluatorName = () => {
     Create a const patternValidation to validate alphanumeric, 
            const patternValidation = "[a-ZA-Z]";
     //If entered evaluator name matches with patternValidation.
             if(validateEvaluatorname accepts) 
             return;     
           }
     //send the form...
           };
      render () {
            return (
         <form onAdd = {this.handleButton}>
          </form>
         );
        } 
      //Create a div element for table to select course with checkbox with const course.
         <div>
            <table>
                  ...
            </table>
         <div>
       Create render() to render the table to DOM.

      Event: 
        A click on add button will call eventHandler
                 HandleButton = (event) => {
      To validate the evaluator from user 
      The evaluator name in the input field and subcourse is saved using setstate
                 this.setState ({ evaluator:event.target.value })
      To validate evaluator, disable the add button
                 this.setState({ disabled: false});
      Will get the evaluator from the user and store the entered evaluator name to the variable.
                let existingEvaluator = [this.state.evaluator];
       To push the stored evaluator to the table.
                existingEvaluator.push ({evaluator:this.state.evaluator });
       }
        Now render the form and table in a div element
         render() {
            return (
            <div>
               <Form Submit = {this.HandleButton/>
             will get the evaluator already exists in the table
                   <Table existingEvaluator = { this.state.existingEvaluator }/>
          </div>
         );
  
        } export default Evaluator;

      Form:
    //This form is generic which is created in the controls folder
    //we use the form accordingly

     import Form from '../controls/Form.js';
      
	...


        ..//controls/Grid.js   (Generic)

    Create a Grid.js as common grid component in controls 
    folder which can be used across screens.
          import React, { Component } from 'react';
          import DataGrid from 'devextreme-react/data-grid'
    Create a External file that contains a global variable for
           var commonData = {
	   columnChooser: {
                    enabled: true
            },
            allowColumnReording: true,
            sorting : {
              mode: 'multiple',
            },
             pager: {
                 visible: true,
                 allowedPageSizes: [10, 20, 30]
	         pageSize :10
              };
      //In the view 
          import React, { Component } from 'react';
          import DataGrid from 'devextreme-react/data-grid'
      DxDataGrid is a grid control which can be used as a react component
          import Grid from './/controls/Grid.js';
      Render the grid to the DOM
           render()
              return (
		var viewData = {

                  dataSource: {
      			  ...
   		  },
   		  columns: [    //can enter your view specific 
        		  ...        values.        
      		  ],
    		  Actions: {
        		  ...                
    		  },
                          ...
                   };
             var grid = $("#myGrid").dxdataGrid(
       //Merge the two sets of values
               $.extend(commonData, viewData)
                  )).dxDataGrd('instance');
        
   	
          
 

























