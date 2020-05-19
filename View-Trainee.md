# Problem Statement 
To view trainee
# Event: 1
on-load
### Possibilities - 1
When trainees list were imported
### Jobs to Done
1. Display last uploaded trainee's list 
2. Populate option in drop down menu with year and batches available
     1. yearUploadedLast and batchUploadedLast should be selected default
### Implementation Plan - 1
1. Create **view.trainee.js** 
2. Create container **ViewTrainee**
3. Import Grid Component, DropDown component
4. Maintain **traineeDetail** in state
4. Create a method **onFilterTrainee()** in **ViewTrainee**
     1. Pass **selectedYear**, **selectedBatch** as parameters to **onFilterTrainee** method
     2. Get trainees list from db and set to **traineeDetail** in state
     3. Filter trainees based on **selectedBatch**, **selectedYear** 
          1. Get trainees based on **selectedYear**, **selectedBatch** using **filter()**
          2. Store Filtered trainees in a **filteredTraineeList** 
          3. Set **filteredTraineeList** to **traineeDetail** in state 
     4. Populate grid component with **traineeDetail**
5. Maintain **yearUploadedLast**, **batchUploadedLast**, **year**, **batch** in **state**
6. In **componentDidMount()** method invoke **onFilterTrainee()**
7. Get**yearUploadedLast**, **batchUploadedLast** from state as **previousYear** and **previousBatch** 
8. Set **previousYear** and **previousBatch** to **year** and **batch** in **state**
9. Pass **year**, **batch** to **onFilterTrainee()**
### Implementation Plan - 2
1. Import **dropDown.component.js**
2. Maintain **yearDetails** and **batchDetails** in state
3. In **componentDidMount()** get year and batches available from database
4. Store it in a **yearAndBatches** variable, set **yearAndBatches.year** to **yearDetails** in state
4. And, set **yearAndBatches.batch** to **batchDetails** in state
5. In **return()**, year and batches are separated as two drop drowns using **<****DropDown****>** component
6. Get **yearUploadedLast** and **batchUploadedLast** from state 
7. Pass **yearUploadedLast**, **batchUploadedLast** to **value** parameter dynamically to **<****DropDown****>** in 
   **return()**
8. Pass properties to **<****DropDown****>**
     1. If year filter, then **<** **DropDown**
                                    **option={yearDetails}**
                                    **value={yearUploadedLast}**
                                    **onChange={onChangeYear}**
                                    **id="year"**
                             **>**
     2. If batch filter, then **<** **DropDown**
                                    **option={batchDetails}**
                                    **value={batchUploadedLast}**
                                    **onChange={onChangeBatch}**
                                    **id="batch"**
                              **>**
### Possibilities - 2
When no trainees list were imported
### Jobs to Done
1. Display a text 'No Trainees to display'
### Implementation Plan
1. Replace Grid Component with label message **No Trainees to display**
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



