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

         10. 

    

   