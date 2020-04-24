# Problem Statement
To add trainees by importing trainees from excel
# Event 1
on upload
### Possibilities - 1
When user uploads file and submit
### Jobs to be Done
1. Browse File for upload
2. Click submit
### Implementation Plan - 1 
1. Create **importTrainee.container.js**
2. Create **ImportTrainee** container
3. Import following
     * **DropDrown** component, 
     * **Grid** component, 
     * **Input** component,
     * **Button** component,
     * **rowCells.json** as **Row**
4. Maintain following in state
     * **file** as null, 
     * **startingRow** as empty array 
     * **filledExcelCells** as empty array
     * **disableYearValue** and **disableBatchValue** as false
5. In **return()**, inside **render()** JSX should contain
     1. A **<****input****>** must be of type **file** 
     2. And **accept** attribute in **<****input****>** must accept only excel files
     3. A **<****label****>** near **Upload File** **<****Button****>**
     4. Use **<** **DropDown**
                  **option={startingRow}**
                  **value="1"**
                  **onChange={onRowChange}**
                  **id="row"**
              **>**
     5. In Grid Component populate with following
          1. **Field**, **Excel Field**, **Sample Data**, 
             **Default Value** as header
          2. **Field** Grid Column should be populated with **<****label****>** tag
          3. **<****label****>** will contain **Employee ID**, **Name**, **Year**, **Batch** as values
          4. **Excel Field** Grid Column should be populated with  **<** **DropDown**
                  **option={filledExcelCells}**
                  **value="1"**
                  **onChange={onCellChange}**
                  **id="row"**
              **>**
          5. **Sample Data** should be populated with ****<******Input****>** component of **type** text
          6. **Default Value** should be populated with **<****Input****>** component
          7. Corresponding **<****Input****>** for **Employee ID**, **Name** Should disabled always
          8. For year and batch , it should depend upon **disableYearValue** and **disableBatchValue**
     6. And **Upload Trainee** **<****Button****>**
6. Create **onFileSelected(event)** for **onChange** event in input file and bind this to state 
     1. Get target value, set value to **file** using **setState**
### Implementation Plan - 2
1. Create **onUploadFile()**, for **onClick** event in upload file button and bind this to state
     1. Check any file is selected, if this.state.file is not null
     2. Then prepare axios, pass URL to that  
     3. Set **file** along with URL
     4. Response from axios will contain columns filled in excel 
     5. Set response to **filledExcelCells** in state
     6. Set **Row** to **startingRow** in state
### Possibilities - 2
When user does select any file and submit
### Jobs to done
1. Display text says 'Select File for Upload!'
### Implementation Plan - 2
1. Maintain **textForInvalidFileUpload** in state
1. In **onUploadFile()**,
     1. Check any file is selected, if this.state.file is null
     2. Set **textForInvalidFileUpload** to **'Select File for Upload!'** using setState
     








