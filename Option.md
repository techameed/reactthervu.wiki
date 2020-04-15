# Problem Statement 
To view trainee
# Event: 1
on-load
### Possibilities
When trainees list were imported
### Jobs to Done
1. Display last uploaded trainee's list 
### Implementation Plan
1. Create **view.trainee.js** 
2. Create container **ViewTrainee**
3. Create a method **OnTraineeFilter()** in **ViewTrainee**
     1. Pass **selectedYear**, **selectedBatch** as parameters to **OnTraineeFilter** method
     2. Get trainees list and store it as **trainee**
     3. Filter trainees based on **selectedBatch**, **selectedYear** 
     4. Store Filtered trainees in a **filteredTraineeList** 
     5. Send **filteredTraineeList** to populate in Grid table
4. Maintain **previousYear**, **previousBatch** in **state**
5. In **componentDidMount()** method invoke **OnTraineeFilter()**
6. And pass **previousYear**, **previousBatch** from state to **OnTraineeFilter(previousYear, previousBatch)**



