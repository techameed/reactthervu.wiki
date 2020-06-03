# Problem Statement 
To view trainee
# Event: 1
on-load
### Possibilities - 1
When trainees list were imported
### Jobs to Done
1. Display last uploaded trainee's list 
### Implementation Plan - 1
1. Create **view.trainee.js** 
2. Create container **ViewTrainee**
3. Import Grid Component, DropDown component
4. In **render()** prepare configurations for Grid component
     * Declare a const variable **gridConfig**
     * const gridConfig = [

                            {
                              columnName:'Employee Id',

                              mappingColumn:'id',

                              basicColumnConfig: 

                                {

                                  flexSize:0.20,

                                  textAlign:'center',

                                }

                            },

                            {
                              columnName:'Trainee',

                              mappingColumn:'name',

                              basicColumnConfig: 

                                {

                                  flexSize:0.20,

                                  textAlign:'center',

                                }

                            },

                            {
                              columnName:'Batch',

                              mappingColumn:'batch',

                              basicColumnConfig: 

                                {

                                  flexSize:0.20,

                                  textAlign:'center',

                                }

                            },
                          
                            {
                              columnName:'Action',

                              mappingColumn:'action',

                              isAction:true,

                              actionConfigList:

                                [
                                  {
                                    useEditIcon: true, 

                                    iconConfig : 

                                      {              
 
                                        name:   'Edit',

                                        callBack: onEdit,

                                      },

                                    useLink : true,

                                    linkConfig :

                                     {

                                       url : '',

                                       callBack: onEdit,

                                     }

                                  },
                
                                ],

                              basicColumnConfig: 

                               {

                                 flexSize:0.20,

                                 textAlign:'center',

                               }

                           }

                         ]  

5. In **return()** of view trainee
     1. Create a link and prepare for add trainee and import trainee with **/addtrainee** and **/importtrainee** 
         * Install Link from react-router-dom from npm
         * Import ProtectedRoute from ./Controls/routes.js
         * Example for Link Usage <Link to="/addtrainee">
         * Example for Protected Route <ProtectedRoute role="admin" path="/add" component={AddTrainee} --and also props 
           needed for AddTrainee--/>

     2. Prepare a Drop Down for year and batch 

         * **yearDetails**, **year**, **batchDetails**, **batch** are maintained in state

         * **<** **DropDown**

                 options={yearDetails}

                 value={year}

                 onChange={onChangeYear}

                 id="year"

            **>**

         * **<** **DropDown**

                              option={batchDetails}

                              value={batch}

                              onChange={onChangeBatch}

                              id="batch"
           **>**
  
     3. Prepare Grid component

          * **trainee** are maintained in state
     
          * **<** **Grid**

                            config={gridConfig}

                            data={trainee}
    
            **>**
6. In **componentDidMount()** method,
     * Get year and batches available from database and store it in a **yearAndBatchDetails** variable
     * Set **yearAndBatchDetails.year** to **yearDetails** in state
     * And, set **yearAndBatchDetails.batch** to **batchDetails** in state
     * Get**yearUploadedLast**, **batchUploadedLast** from state as **previousYear** and **previousBatch** 
     * Set **previousYear** and **previousBatch** to **year** and **batch** in **state**
     * Invoke **onFilterTrainee()** and pass **year**, **batch** from state to **onFilterTrainee()** as arguments  
7. In **onFilterTrainee()** in **ViewTrainee**
     1. Pass **year**, **batch** as parameters to **onFilterTrainee** method
     2. Get trainees list from db and set to **trainee** in state
     3. Filter trainees based on **year**, **batch** 
          1. Get trainees based on **year**, **batch** using **filter()**
          2. Store Filtered trainees in a **filteredTrainee** variable 
          3. Set **filteredTrainee** to **trainee** in state 

### Implementation Plan - 2
1. Import **dropDown.component.js**
2. Maintain **yearDetails** and **batchDetails** in state
3. In **componentDidMount()** get year and batches available from database
4. Store it in a **yearAndBatchDetails** variable, set **yearAndBatchDetails.year** to **yearDetails** in state
4. And, set **yearAndBatchDetails.batch** to **batchDetails** in state
5. In **return()**, year and batches are separated as two drop drowns using **<****DropDown****>** component
6. Get **yearUploadedLast** and **batchUploadedLast** from state 
7. Pass **yearUploadedLast**, **batchUploadedLast** 
8. Pass properties to **<****DropDown****>**
     1. If year filter, then **<** **DropDown**
                                    **options={yearDetails}**
                                    **value={yearUploadedLast}**
                                    **onChange={onChangeYear}**
                                    **id="year"**

                             **>**
     2. If batch filter, then 
# Event: 2
on-change
### Possibilities
View trainees list based on **selectedYear**, **selectedBatch**
### Jobs to Done
1. Select year, batch 
2. Get trainees list based on year and batch
3. Display Trainee List 
### Implementation Plan - 1
1. Select year and batch from filter
2. Main **year** and **batch** in state
3. Define **onChangeYear()** and **onChangeBatch()** to handle **onChange** in select
4. In onChangeYear(), get target value change year state value 
   using **setState()**. Once state value is changed invoke **onFilterTrainee()**
5. Pass year and batch to **onFilterTrainee(selectedYear, selectedBatch)** from state
6. Get **filteredTraineeList** and populate in Grid
7. In onChangeBatch(), get target value change year state value 
   using **setState()**. Once state value is changed invoke **onFilterTrainee()**
8. Pass year and batch to **onFilterTrainee(selectedYear, selectedBatch)** from state
9. Get **filteredTraineeList** and set to **traineeDetails** in state 
10. Populate Grid Component with **traineeDetails** in state 
# Event: 3
on-click
### Possibilities
When Add Trainee is clicked
### Jobs to Done
1. Prepare Link for add trainee
2. Prepare route for add trainee
### Implementation Plan - 1
1. Prepare link using **Link** from react-router-dom
2. Set '/addTrainee' to the **to** attribute in Link
### Implementation Plan - 2
1. Import ProtectedRoute from route.js
2. Prepare ProtectedRoute for '/addTrainee' and Pass props to it
### Possibilities
When Update Trainee is clicked
### Jobs to Done
1. Prepare Link for Update trainee
2. Prepare route for Update trainee
### Implementation Plan - 1
1. Prepare link using **Link** from react-router-dom
2. Set '/updateTrainee' to the **to** attribute in Link
### Implementation Plan - 2
1. Import ProtectedRoute from route.js
2. Prepare ProtectedRoute for '/updateTrainee' and Pass props to it



