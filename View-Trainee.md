# Problem Statement 
To view trainee
# Event: 1
on-load
### Possibilities - 1
When trainees list were imported
### Jobs to Done
1. Display last uploaded trainee's list 
2. Populate option in drop down menu with year and batches available
     1. previousYear and previousBatch should be selected default
### Implementation Plan - 1
1. Create **view.trainee.js** 
2. Create container **ViewTrainee**
3. Import Grid Component, Filter component
4. Create a method **onFilterTrainee()** in **ViewTrainee**
     1. Pass **selectedYear**, **selectedBatch** as parameters to **onFilterTrainee** method
     2. Get trainees list and store it as **trainee**
     3. Filter trainees based on **selectedBatch**, **selectedYear** using **filter()**
          1. In **filter()**, get trainees when batch and year from trainee, 
             And **selectedYear**, **selectedBatch** are same 
          2. Store Filtered trainees in a **filteredTraineeList** 
     4. Send **filteredTraineeList** to populate in Grid table
5. Maintain **previousYear**, **previousBatch** in **state**
6. In **componentDidMount()** method invoke **onFilterTrainee()**
7. And pass **previousYear**, **previousBatch** from state to **onFilterTrainee(previousYear, previousBatch)**
### Implementation Plan - 2
1. Import **filter.component.js**
2. Get **previousYear** and **previousBatch** from state 
3. Pass **previousYear**, **previousBatch** to **value** parameter dynamically to **select** in **return()**
4. In **componentDidMount()** get year and batches available from database
5. Store it in a **yearAndBatches** variable
6. In **return()**, map year and batches separately as two drop drowns using **<****Filter****>** component
7. Pass properties to  **<****Filter****>** 
     1. If year filter, then **<****Filter**** **value={year}**>**
     2. If batch filter, then **<****Filter**** **value={batch}**>**
### Possibilities - 2
When no trainees list were imported
### Jobs to Done
1. Display a text 'No Trainees to display'
### Implementation Plan
1. Replace Grid Component with label message **No Trainees to display**
# Event: 2
on-load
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
9. Get **filteredTraineeList** and populate in Grid

