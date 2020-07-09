## Event : Generic component Grid (onLoad)  
 
### Jobs to be done: 
1. create a functional component for grid.
1. Destructure the props {config, data}
1. Create a wrapper for grid and header.
1. Create a functional component for header.
     * Create header data based on config length.
1.create a wrapper for row data
1. Create a functional component for rows. 
     * Create a list and row data based on data length

### Heading:
    Generic Grid component
    @param - props
    props contains config, data object 
     state = {
      config: [
          {
          columnName: 'Employee Name',
          mappingColumn: 'employeeName',
          basicColumnConfig:
          {
            flexSize: 0.35,
            textAlign: 'left',
          }
        },
        {
          columnName: 'Sub Course',
          mappingColumn: 'subCourse',
          doUseMultiSelect:true,
          basicColumnConfig:
          {
            flexSize: 0.40,
            textAlign: 'center',
          }
        },

      
        {
          columnName: 'Action',
          mappingColumn: 'action',
          isAction: true,
          actionConfigList: [
            {
              useEditIcon: true,
              iconConfig:
              {
                name: 'Edit',
                callBack: this.onEdit,
              }
            },
            {
              useDeleteIcon: true,
              iconConfig:
              {
                name: 'Delete',
                callBack: this.onDelete,
              }
            },
          ],
          basicColumnConfig:
          {
            flexSize: 0.30,
            textAlign: 'center',
          }
        }
      ],
      data: [
        {
          yearBatch: '2019 /B1',
          employeeId: 10670,
          employeeName: 'Kalathur Kannama',
          subCourse:{
            multiSelectConfig : {
              disabled:true,
              placeholder:'select the cource',
              callBack:this.callBack,
              optionHeight:'100px',

              options:[
                {
                  id:1,
                  value:'Data Base',
                  isChecked:true,
                },
                {
                  id:2,
                  value:'OOPS',
                  isChecked:true,
                },
                {
                  id:3,
                  value:'Java',
                  isChecked:!true
                },
                {
                  id:4,
                  value:'web service',
                  isChecked:!true,
                },
                {
                  id:5,
                  value:'Python',
                  isChecked:false,
                },
                {
                  id:6,
                  value:'Kotlin',
                  isChecked:false,
                },
                {
                  id:7,
                  value:'HTML',
                  isChecked:false,
                },
                {
                  id:8,
                  value:'Java script',
                  isChecked:false,
                },
                {
                  id:9,
                  value:'Java script',
                  isChecked:false,
                }
              ],
            },
          },
          status: 'completed',
          isChecked: false
        },
        {
          yearBatch: '2019 /B1',
          employeeId: 10671,
          employeeName: 'Maja Mayandi',
          subCourse:{
            doUseMultiSelect:true,
            multiSelectConfig : {
              disabled:true,
              placeholder:'select the cource',
              callBack:this.callBack,
              optionHeight:'100px',
              options:[
                {
                  id:1,
                  value:'Data Base',
                  isChecked:false,
                },
                {
                  id:2,
                  value:'OOPS',
                  isChecked:false,
                },
                {
                  id:3,
                  value:'Java',
                  isChecked:true
                },
                {
                  id:4,
                  value:'web service',
                  isChecked:true,
                },
                {
                  id:5,
                  value:'Python',
                  isChecked:false,
                },
                {
                  id:6,
                  value:'Kotlin',
                  isChecked:false,
                },
                {
                  id:7,
                  value:'HTML',
                  isChecked:false,
                },
                {
                  id:8,
                  value:'Java script',
                  isChecked:false,
                },
                {
                  id:9,
                  value:'Java script',
                  isChecked:false,
                }
              ],
            },
          },  
                  status: 'completed',
          isChecked: false
        },
        {
          yearBatch: '2019 /B1',
          employeeId: 10672,
          employeeName: 'Nettah Koku',
          doUseMultiSelect:true,
          subCourse:{
            multiSelectConfig : {
              disabled:true,
              callBack:this.callBack,
              optionHeight:'100px',

              options:[
                {
                  id:1,
                  value:'Data Base',
                  isChecked:false,
                },
                {
                  id:2,
                  value:'OOPS',
                  isChecked:false,
                },
                {
                  id:3,
                  value:'Java',
                  isChecked:false
                },
                {
                  id:4,
                  value:'web service',
                  isChecked:false,
                },
                {
                  id:5,
                  value:'Python',
                  isChecked:true,
                },
                {
                  id:6,
                  value:'Kotlin',
                  isChecked:true,
                },
                {
                  id:7,
                  value:'HTML',
                  isChecked:false,
                },
                {
                  id:8,
                  value:'Java script',
                  isChecked:false,
                },
                {
                  id:9,
                  value:'Java script',
                  isChecked:false,
                }
              ],
            },
          },          status: 'completed',
          isChecked: false
        },
        {
          yearBatch: '2019 /B1',
          employeeId: 10680,
          employeeName: 'Mars',
          doUseMultiSelect:true,
          subCourse:{
            multiSelectConfig : {
              disabled:true,
              callBack:this.callBack,
              optionHeight:'100px',

              options:[
                {
                  id:1,
                  value:'Data Base',
                  isChecked:false,
                },
                {
                  id:2,
                  value:'OOPS',
                  isChecked:false,
                },
                {
                  id:3,
                  value:'Java',
                  isChecked:!false
                },
                {
                  id:4,
                  value:'web service',
                  isChecked:false,
                },
                {
                  id:5,
                  value:'Python',
                  isChecked:true,
                },
                {
                  id:6,
                  value:'Kotlin',
                  isChecked:true,
                },
                {
                  id:7,
                  value:'HTML',
                  isChecked:false,
                },
                {
                  id:8,
                  value:'Java script',
                  isChecked:false,
                },
                {
                  id:9,
                  value:'Java script',
                  isChecked:false,
                }
              ],
            },
          },          status: 'completed',
          isChecked: false
        },
      ]
    }
      
     sample usage:  <Grid config={state.config} data={state.data} />
        
### Implementation:

1. Create a functional component for grid.
    * Name the functional component as Grid which is type of 
      const.
    * Export it as Default.

1. Then Destructure the props
    * Destructure the props config, data.

1. Create a wrapper for grid and header.
    * create a wrapper for grid and give a class name as grid.
    * create a wrapper for header row and give a class name as header
      class contains display flex which is parent for header data.

1. Create a functional component for header.

    * create a file in control folder name it as GridHeader.component
    * create a functional component name it as GridHeader which is 
      of type const and export it.
    * destructure the props config.
    * Inside the return create header data based on config length so 
      use map function for create a header data,
    * inside the map function create a div give a class name as header-data
      check if doUseCheckBox and checkBoxConfig.useForHeader true then import input from control folder
      with props type, onChange for when select all checks whole data will 
      select so we can give data object to that handler. 
      example <Input type={config.inputConfig.type} onchange={() => { config.inputConfig.callBack(header) }}
    *  Display the config.columnName it is a column name which is already formatted. 

    *  css : 
        Header data have flex property and pass the value from 
        config.basicColumnConfig.columnFlexSize(as a inline css).
        style align is also configurable so pass it as textAlign. 

1. create a wrapper for row data
    * create a row based on data length so use data.map function for create
      a wrapper give a css class name as row.
    * Inside that wrapper use GridRow component with props config, data.

1. Create a functional component for rows. 
     * create a file in control folder name it as GridRow.component.
     * create a functional component name it as GridRow which is 
       of type const and export it.
     * destructure the props config and data.
       config 
*      BasicCloumnConfig 
         - columnFlexSize
         - textAlign 
*      useInput
         - type
         - value
         - checked
         - callBack
*      useDropDown
         - value
         - option
         - callBack
*      isAction  
         - useEditIcon
         - useDeleteIcon   
     data 
       - isCurrentlyEdit
       - inputboxConfig 
       - useDoneIcon
     * Inside the return create row data based on config length so 
       use map function for create a row data,
       inside the map function create a div give a class name as row-data
     * we used config.map so we get each header.
     * check if doUseInput true then use input from control with props value 
       (pass the props type,onChange,placeHolder from inputConfig)
     * check if config.doUseDropDown true then import a drop down list 
       from control folder with props dropDownConfig.callback function
       dropDownConfig.option. 
     * check if header.isAction true then create a action based on 
       header.actionConfigList length so use map function Inside the 
       map function check if !data.useDoneIcon and useEditIcon true then import from material ui
       icons(Edit) with props onClick= { () => action.callBack(current data) )
     * check if data.useDoneIcon true the use material ui icons(Done) 
       with props onClick= { () => action.callBack(current data) ).  
     * check if useDeleteIcon true then import from material ui icons(Delete)
       with props onClick= { () => action.callBack(current data) ).
     * check if useLink is true use link from control folder with props
       url and callBack.  
     * check if data.currentEdit and data.doUseDropDown true then import a drop down list 
       from control folder with props dropDownConfig.callback function
       dropDownConfig.option. 
     * Give row data which is data[config.mappingcolumn].
   css : 
        Row data have flex property and pass the value from 
        config.basicColumnConfig.columnFlexSize(as a inline css).
        style align is also configurable so pass it as textAlign. 
       

### Sequence Diagram : 
![Grid](https://user-images.githubusercontent.com/63367358/82193499-168d2a80-9913-11ea-8884-fe11dd56f862.png)

## Event : onEdit (editable row).

### Jobs to be done: 
1.    create a handler for edit icon in parent.
1.    get the respective row data index.
1.    add the state data[index] values 
1.    In grid part pass the current index of row data.

### Implementation plan:

1. create a handler for edit icon in parent.
     - create a function name it as OnEdit which accepts index as parameter.

1. add the state data[index] values.
     - get the state.data store it in one varaible modifiedData.
     -  {   
           employeeName: 'Rocky', 
           yearBatch: 2019 B1,     
           isCurrentlyEdit: true,
           inputConfig: [
             { 
               mappingColumn: 'yearBatch'
               onChange:onchangeName,

             },
             { 
               mappingColumn: 'yearBatch'
               onChange:onchangeName,
             }
           ],
           
           useDoneIcon: true,           
           iconConfig : 
             {               
               name:   'Done',
               callBack: onEditDone,
             },
           doUseMultiCheckDropDown:true,
           multiCheckDropDownconfig:
             {
               mappingColumn:'employeeName',
               id:1,
               option: ['prabha ', 'dinesh', 'karthick'],
             }
        }
     - set above object to data[index] which is select row.
1. In grid pass the index to callBack for edit icon onClick function

## Event : onDone (after filling values)

### Job to be done:
1.   create a on function for done icon onclick event
1.   Do ajax call with item

### Implementation plan : 
1.  create a on function for done icon onclick event 
      * In parent component create a onclick handler for done icon
        which accepts item and index  
2.  Do ajax call with item
      * Ingrid part pass the item to callBack for done icon onClick function
        get the items and do ajax call with recpective url and put method.

## Event : NoRecordFound

### Jobs to be done:
1.  Give a no record message when data length is zero.

### Implementation plan : 
1.  Give a no record message when data length is zero.
      *  In Grid component check if data.length is zero display the
         NO RECORDS FOUND message in body part of grid 
      *  NO changes in header part. 
### Sequence Diagram :
![Grid](https://user-images.githubusercontent.com/63367358/82193634-46d4c900-9913-11ea-83e9-46a19c5bc55a.png)
     