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
* The details in the dropdowns are stored in the json file, import them and use it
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

**On Load**
### Implementation Plan - 1
1. Create **AssignEvaluator.js** 
1. Import Grid Component, DropDown component and Button component
1. By default, dropdowns have their respective label of Year, Batch, Subcourse
1. Import year, batch, subcourse details from yearBatch.json file 
     
   **code**

        import React, { Component } from 'react';
        import DropDown from './Control/DropDown/DropDown.js'
        import Button from './Control/Button/Button.js'
        import Grid from './Control/Grid/Grid.js'
        import Details from './yearBatch.json';

        class AssignEvaluator extends Component {
 
           constructor() {
              super();
              this.state = {
                details : [],
                yearDetails: [],
                batchDetails: [],
                subCourseDetails: [],
                year: [],
                batch: [],
                subcourse: [],
                searchButton : [ {
                   name : 'Search';
                   isPrimary : true;
                  }
                ]
                assignButton : [ {
                   name : 'Assign';
                   isPrimary : true;
                  }
                ]
               }
               config : [],
               data : []
            }

          componentDidMount() {

              fetch( //GET Call )
                .then((response) => response.json())
                .then(list => {
                 this.setState({ 
                     details : list,
                     yearDetails: this.state.details.year,
                     batchDetails: this.state.details.batch,
                     subCourseDetails: this.state.details.subcourse });
                });
          }


          fetchData = () => {

            fetch( //GET Call )
           .then((response) => response.json())
           .then(dataList => {
              this.setState({ data: dataList });
           });
         }
  
         onYearValueChange = (event) => {
            this.setState({
                year: event.target.value
                }, () => {
                console.log(this.state.year)
            })
         }

         onBatchValueChange = (event) => {
             this.setState({
                 batch: event.target.value
                 }, () => {
                 console.log(this.state.batch)
              })
         }

         onSubcourseValueChange = (event) => {
             this.setState({
                 subcourse: event.target.value
                  }, () => {
                  console.log(this.state. subcourse)
             })
         }

         onSearchButtonClick = () => {
           // Search axios call
         }

         onAssignButtonClick = () => {
           // Create axios call
         }

         render() {
           return (
             <div>
                <DropDown id="year" 
                    option={this.state.yearDetails} 
                    onChange={this.onYearValueChange} 
                    value={this.state.year} />
                <DropDown id="batch" 
                    option={this.state.batchDetails} 
                    onChange={this.onBatchValueChange} 
                    value={this.state.batch} />
                <DropDown id="subcourse" 
                    option={this.state.subCourseDetails} 
                    onChange={this.onSubcourseValueChange} 
                    value={this.state.subcourse} />
                <Button name={this.state.searchButton.name}
                        isPrimary={this.state.searchButton.isPrimary}
                        onClick={this.onSearchButtonClick} />
                <Button name={this.state.assignButton.name}
                        isPrimary={this.state.assignButton.isPrimary}
                        onClick={this.onAssignButtonClick} />
                <Grid config={config} data={data} />
              </div>
           );
         }
        }

        export default AssignEvaluator ;

**yearBatch.json** // Sample data for year, batch, subcourse

        {
          "year" : [
             "2015",
             "2016",
             "2017"
          ],
          "batch" : [
             "B1",
             "B2",
             "B3"
          ],
          "subcourse" : [
             "java",
             "HTML/CSS"
          ]
       }
5. Import button component 
     
        **code**

        import React, { Component } from 'react';
        import DropDown from './DropDown.js'
        import Button from './Button.js'
        import Details from './yearBatch.json';

        class AssignEvaluator extends Component {
 
           constructor() {
              super();
              this.state = {
                searchButton : [ {
                   name : 'Search';
                   isPrimary : true;
                  }
                ]
                assignButton : [ {
                   name : 'Assign';
                   isPrimary : true;
                  }
                ]
              }
            }

         render() {
           return (
             <div>
                <Button name={this.state.searchButton.name}
                        isPrimary={this.state.searchButton.isPrimary}
                        onClick={this.onButtonClick} />
                <Button name={this.state.assignButton.name}
                        isPrimary={this.state.assignButton.isPrimary}
                        onClick={this.onButtonClick} />
              </div>
           );
         }
        }
          
        export default AssignEvaluator;
