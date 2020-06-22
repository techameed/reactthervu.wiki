## Problem Statement:
   To view evaluation status
 
## onLoad

## Jobs to be done:
   By default first batch details will be displayed.

## Implementation:

   1.Create a container ViewEvaluation.js which uses to manage state.

   2.Import grid component.

   3.Import Dropdown component.

   4.render() prepare configs for Grid.

   5.Declare a const variable gridConfig.
          
             const gridConfig = [

                 {
                   columnName:'Publish',

                   mappingColumn:'checkbox',                     
                      
                     

                 },

                 {
                   columnName:'Year/Batch',

                   mappingColumn:'2019/B1',

                   basicColumnConfig: 

                     {
 
                       flexSize:0.20,

                       Align:'center',

                     }

                 },

                 {
                   columnName:'EmployeeId',

                   mappingColumn:'Id',

                   basicColumnConfig: 

                     {

                       flexSize:0.20,

                       textAlign:'center',

                     }

                 },
                              
              ] 
     6. return()

        Create a Dropdown for

        Year

        Batch

        SubCourse
  
        Status

      7. * Dropdown

            options={yearDetails}

            value={year}

            onChange={onChangeYear}

            id="year"


          * Dropdown

               option={batchDetails}

               value={batch}

               onChange={onChangeBatch}

               id="batch"

           * Dropdown

               options={CourseDetails}

               value={course}

               onChange={onChangeCourse}

               id="course"


            * Dropdown

               option={status}

               value={status}

               onChange={onChangeStatus}

               id="status"

     

        9. ComponentDidMount()

            *Get Year, Batch, Subcourse available from DB and store in a variable
 
            *Set yearAndBatch.year details to yearDetails in state

            *Set yearAndBatch.batch details to batchDetails in state
            
            *Set subCourse.course details to subCourse in state

            *Set lastYear and lastBatch to year and batch in state

            *Set subCourse to subCourse in state

## onChange:

## Problem Statement: 

            View evaluation status based on the selection of year, batch, subCourse, status and present in grid

## Jobs To Be Done:

           *Select year, batch, subcourse, and status in the dropdown.

           *Get employees list based on the selection in the dropdown.

           *Display employees list with their evaluation status in the grid,

## Implementation:

           *Invoke onFilterEvaluation() and pass year, batch, subcourse, status from state to onFilterEvaluation() as 
            arguments

           *onFilterEvaluation() in viewEvaluation

           *Get employees list with evaluation status from db and set to viewEvaluation in state

           *Filter employees based on year, batch, subCourse 
            and status

           *Get employees based on year, batch, subcourse using filter()

           *Store filtered employees in a filteredEmployee variable

           *Set filteredEmployee to viewEvaluation in state

           *Select year, batch, subCourse, status from filter.

           *Define onChangeYear(), onChangeBatch(), onChangeSubCourse(), onChangeStatus() to handle onChange in select.

           *In onChangeYear(), onChangeBatch(), onChangeSubCourse(), onChangeStatus(), get value change using setState()
 
           *Once state value is changed invoke onFilterEvaluation()

           *Get filteredEvaluationList and populate in grid

           *Pass year, batch, subCourse, status to onFilterEvaluation from state

           *Get filteredEvaluationList and set to evaluationDetails in state

           *Populate Grid Component with evaluationDetails in state

           *Create grid Component
              
                     *ViewEvaluation is maintained in state
  
                     *Grid Component
                        
                           *config = {gridConfig}

                           *data = {viewEvaluation}

## onClick :

## ProblemStatement : 
 
             *When the publish button is clicked



    

   