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
3. Import Grid Component
4. Create a method **OnTraineeFilter()** in **ViewTrainee**
     1. Pass **selectedYear**, **selectedBatch** as parameters to **OnTraineeFilter** method
     2. Get trainees list and store it as **trainee**
     3. Filter trainees based on **selectedBatch**, **selectedYear** 
     4. Store Filtered trainees in a **filteredTraineeList** 
     5. Send **filteredTraineeList** to populate in Grid table
5. Maintain **previousYear**, **previousBatch** in **state**
6. In **componentDidMount()** method invoke **OnTraineeFilter()**
7. And pass **previousYear**, **previousBatch** from state to **OnTraineeFilter(previousYear, previousBatch)**
### Implementation Plan - 2
1. Get **previousYear** and **previousBatch** from state 
2. Pass **previousYear**, **previousBatch** to **value** parameter dynamically to **select** in **return()**
3. In **componentDidMount()** get year and batches available from database
4. Store it in a **yearAndBatches** variable
5. In **return()**, map year and batches separately as two drop drowns in **option** inside **select**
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
1. Select year and batch from **option**
2. Main **year** and **batch** in state
3. Define **OnYearChange()** and **OnBatchChange()** to handle **onChange** in select
4. In OnYearChange(), get target value change year state value 
   using **setState()**. Once state value is changed invoke **OnTraineeFilter()**
5. Pass year and batch to **OnTraineeFilter(selectedYear, selectedBatch)** from state
6. Get **filteredTraineeList** and populate in Grid
7. In OnBatchChange(), get target value change year state value 
   using **setState()**. Once state value is changed invoke **OnTraineeFilter()**
8. Pass year and batch to **OnTraineeFilter(selectedYear, selectedBatch)** from state
9. Get **filteredTraineeList** and populate in Grid

