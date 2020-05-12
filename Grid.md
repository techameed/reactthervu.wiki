### Problem Statement:
1. To create a grid which can be used as generic component .
 
### Jobs to be done: 
1. create a functional component for grid.
1. Destructure the props
1. Create a wrapper for grid and header.
1. Create a function of calculateFlexLength(header).  
1. Create a functional component for header.
     * Create header data based on keys length.
1.create a wrapper for row data
1. Create a functional component for rows. 
     * Create a list and row data based on data length.
1. create a footer.
     * create a footer list data based on footer length

### Heading:
    Generic Grid component
    @param - props
    props contains config, data object 
    config: [
              { 
                headerName:'selectAll', 
                useInput: true, 
                inputConfig: 
                  {
                    type:'checkBox',
                    value:'selectall',
                    checked:{onChecked},
                    callBack: onChangeCheckBox,
                    useForHeader:true
                  },
                basicColumnConfig: 
                  {
                    columnFlexSize:0.10,
                    textAlign:'center',
                  }
              },
              {
                headerName:'Employee Name',
                mappingColumn:'employeeName',
                basicColumnConfig: 
                  {
                    columnFlexSize:0.20,
                    textAlign:'center',
                  }
              },
              {
                headerName:'Year Batch',
                mappingColumn:'yearBatch',
                basicColumnConfig: 
                  {
                    columnFlexSize:0.20,
                    textAlign:'center',
                  }
              },
              { 
                headerName:'Gender',
                useInput:true,
                inputConfig:
                  {
                    type:'radio',
                    value:'male',
                    callBack:{onChangeGender},
                    checked:{checkGender}
                  },
                basicColumnConfig: 
                  {
                    columnFlexSize:0.10,
                    textAlign:'center',
                  }     
              },
              {
                headerName:'evaluator',
                useDropDown:true,
                dropDownConfig:
                  {
                    value:{evaluatorName},
                    option:
                      {
                        evaluatorName: ['prabha', 'dinesh', 'karthick']
                      },
                    callBack:onChangeEvaluator,
                  }
                basicColumnConfig: 
                  {
                    columnFlexSize:0.20,
                    textAlign:'center',
                  }
              },
              {
                headerName:'Action',
                mappingColumn:'action',
                isAction:true,
                actionConfigList:
                  [
                    {
                      name:   'Edit',
                      useEditIcon: true,
                      callback: onEdit
                    },
                    {
                      name: 'Delete',
                      useDeleteIcon: true,
                      callback: onDelete
                    }
                  ],
                  basicColumnConfig: 
                    {
                      columnFlexSize:0.20,
                      textAlign:'center',
                    }
              }
         ]
    
       data : 
             [
               {
                 employeeName: 'Rocky', 
                 yearBatch: 2019 B1, 
               },
               {
                 employeeName: 'Nagu',
                 yearBatch: 2019 B2, 
               }
             ]   
      
     sample usage:  <Grid config={config} data={data} />
        
### Implementation:

1. Create a functional component for grid.
    * Name the functional component as Grid which is type of 
      const.
    * Export it as Default.

1. Then Destructure the props
    * Destructure the props header, data, footer.

1. Create a wrapper for grid and header.
    * create a wrapper for grid and give a class name as grid.
    * create a wrapper for header row and give a class name as header
      class contains display flex which is parent for header data.

1. Create a function of calculateFlexLength(header).
      - create a variable length = 1
      - check if isCheckable true then return 0.15
      - If basicColumnConfig is used then give as per the type 'wider' means return 
        (length*header.basicColumnConfig.length)
      - smaller means divide with length(length/header.basicColumnConfig.length).
      - Return length.


1. Create a functional component for header.

    * create a file in control folder name it as GridHeader.component
    * create a functional component name it as GridHeader which is 
      of type const and export it.
    * destructure the props header.
    * Inside the return create header data based on header length so 
      use map function for create a header data,
    *  inside the map function create a div give a class name as header-data
       check if header.isCheckable true then import input from control folder
       with props type, onChange for when select all checks whole data will 
       select so we can give data object to that handler. 
       example <Input type='checkBox' onchange={() => { header.callBack(data) }}
    *  Display the header.name it is a column name which is already formatted. 
    *  Sorting will also come here in future

    *  css : 
        Header data have flex property(as a inline css) which is assign to calculateFlexLength(header). 

1. create a wrapper for row data
    * create a row based on data length so use data.map function for create
      a wrapper give a css class name as row.
    * Inside that wrapper use GridRow component with props header, data.

1. Create a functional component for rows. 
     * create a file in control folder name it as GridRow.component.
     * create a functional component name it as GridRow which is 
       of type const and export it.
     * destructure the props header and data.
     * Inside the return create row data based on header length so 
       use map function for create a row data,
       inside the map function create a div give a class name as row-data
     * we used header.map so we get each header check if isCheckable then 
       import input checkbox from control folder. 
     * Same like checkbox check isRadio is true then import radio from 
       control folder based on radioConfig.values keys use map function 
       for each value create radio button.
     * check if header.isAction true then create a action based on 
       header.actionConfigList length so use map function Inside the 
       map function check if useEditIcon true then import from material ui
       icons with props onClick= { () => action.callBack(current data) )
       also check if useDeleteIcon true then import from material ui icons
       with props onClick= { () => action.callBack(current data) ).
     * check if header.isDropDown true then import a drop down list 
       from control folder with header.dropDownConfig.callback function
       dropDownConfig.option array. 
     * Give row data which is data[header.mappingcolumn].
   css : 
       Row data have flex property(as a inline css) which is assign to calculateFlexLength(header). 
       
1. Create a footer
     * create a wrapper for footer in Grid component give
      css class name as footer data which dont have flex 
      display because it has no column.
     * Import footer with props footer.
     * create a component in another file Grid.Footer
     * based on footer length create a footer data
     * check if useInput then import input from control folder
      with props.
     

### Sequence Diagram : 
![Grid](https://user-images.githubusercontent.com/63367358/80681220-db4ec700-8add-11ea-9868-1363a09a2842.png)