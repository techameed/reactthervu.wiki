**Problem Statement:**

* To assign evaluator to the individual trainee in selected year and batch

**Jobs To Be Done:**

* Create a AssignEvaluator.js file as a class based component to manage state and handle event
* Import DropDown & Button component from control folder 
* Render the DropDown component in AssignEvaluator.js file as needed for the design
* The drop-down is for selecting  year, batch, subcourse and evaluator name 
* Render the Button component in AssignEvaluator.js file for the search and assign button
* Import Grid component from control folder 
* The Grid contain fields such as Year/Batch, EmployeeId, EmployeeName, Evaluator 
 
**Possibilities**
    
* On load
* Without select dropdowns
* With select dropdowns

1. **On Load**

* When admin used to click Assign Evaluator in leftpanel, 
* The Assign Evaluator page should render in the right side 
* Each drop-down in the right panel will placed with their respective label of Year, Batch, Subcourse
* Next to drop-downs button, search button should be placed
* Every drop-down should display in a row order
* The grid in the page should be empty below the drop-down
* Assign button at bottom right side of the page.

2. **Without select dropdowns**

* If admin used to click the search button without selecting the drop-downs, the search button should be disable
* The grid should be empty 

3. **With select dropdowns**

* If admin used to select all the dropdowns in the page of which year, batch, subcourse 
* Then the search button should be enable 
* After the search button is clicked, the details related to dropdown selection should be prepopulated in the grid 
* The Grid contain fields such as Year/Batch, EmployeeId, EmployeeName, Evaluator
* Evaluator column should have the dropdown to select evaluator name of related sub course in the dropdown
* After every dropdown in evaluator column is filled, then click assign button below the grid, so that the details will 
  save in database using the axios call
* Once it is saved, the grid should be emptied and dropdowns will return to its default value 

**Implementation plan:**

    import React, { Component } from 'react';    
    import Button from './control/Button.js';
    import Dropdown from './control/Dropdown.js';

    class AssignEvaluator extends Component {
      
       constructor() {
          super();
          this.state = {};
       }


        return (
           <div>
              <Dropdown>
                  {state}
              </Dropdown>
           </div>
    );

    }
    
    export default AssignEvaluator ;

**With select dropdowns**
### Implementation Plan - 1
1. Create **AssignEvaluator.js** 
2. Import Grid Component, DropDown component and Button component
3. Maintain **traineeDetail** in state
4. Create a method **onFilterTrainee()** in **AssignEvaluator**
     1. Pass **selectedYear**, **selectedBatch** as parameters to **onFilterTrainee** method
     2. Get trainees list from db and set to **traineeDetail** in state
     3. Filter trainees based on **selectedBatch**, **selectedYear** 
          1. Get trainees based on **selectedYear**, **selectedBatch** using **filter()**
          2. Store Filtered trainees in a **filteredTraineeList** 
          3. Set **filteredTraineeList** to **traineeDetail** in state 
     4. Populate grid component with **traineeDetail**
5. In **componentDidMount()** method invoke **onFilterTrainee()**

### Implementation Plan - 2
1. Import **dropDown.component.js**
2. Maintain **yearDetails**,**batchDetails** and **subcourseDetails**in state
3. In **componentDidMount()** get year,batches and subcourse available from database
4. Store it in a **yearAndBatches** variable, set **yearAndBatches.year** to **yearDetails** in state
4. And, set **yearAndBatches.batch** to **batchDetails** in state and set **yearAndBatches.subcourse** to 
   **subcourseDetails** in state
5. In **return()**, year,batches and subcourse are separated as two drop drowns using **<****DropDown****>** component 
6. Pass **previousYear**, **previousBatch** to **value** parameter dynamically to **<****DropDown****>** in **return()**
7. Pass properties to **<****DropDown****>**
     1. If year filter, then **<** **DropDown**
                                    **option={yearDetails}**
                                    **value={yearDetails}**
                                    **onChange={onChangeYear}**
                                    **id="year"**
                             **>**
     2. If batch filter, then **<** **DropDown**
                                    **option={batchDetails}**
                                    **value={batchDetails}**
                                    **onChange={onChangeBatch}**
                                    **id="batch"**
                              **>**
     3. If subcourse filter, then **<** **DropDown**
                                    **option={subcourseDetails}**
                                    **value={subcourseDetails}**
                                    **onChange={onChangeSubcourse }**
                                    **id="subcourse "**
                              **>**

**On Load**
### Implementation Plan
1. Create **AssignEvaluator.js** 
2. Import Grid Component, DropDown component and Button component
3. By default, dropdowns have their respective label of Year, Batch, Subcourse
     
   **code**

        constructor() {
         super()
         this.state = {
         year: [
           {
             id = "year",
             value = "2018",
             onChange = onYearChange(),
             option = { 
               "year": [ "2015", "2016" ] 
             },
           }
          ]
         batch: [
           {
              id = "batch",
              value = "2018",
              onChange = onBatchChange(),
              option = { 
                 "batch": [ "2015", "2016" ] 
              },
           }
         ]
         subcourse: [
          {
             id = "course",
             value = "subcourse",
             onChange = onSubcourseChange(),
             option = { 
                 "subcourse": [ "java basics", "web service" ] 
             },
           }
         ]
         button : [
          {
           name:"Search", 
           isPrimary: true,
           onClick : onButtonClick()
          }
         ]
        }
       }
      
        onYearChange = (event) => {
           this.setState({ value: event.target.value });
        };

        onBatchChange = (event) => {
           this.setState({ value: event.target.value });
        };
      
        onSubcourseChange = (event) => {
           this.setState({ value: event.target.value });
        };

        onButtonClick = () => {
          console.log('Ajax call');
        }