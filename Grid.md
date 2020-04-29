### Problem Statement:
1. To create a grid which can be used as generic component .
 
### Jobs to be done: 
1. create a functional component for grid.
1. Destructure the props
1. Create a wrapper for grid and header.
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
    props contains header, data object 
    header : [
          {
            isCheckable: true, 
            checkBoxConfig : {
              name:' Select All', 
              callBack: onChangeCheckBox,
              mappingColumn : selectAll
            }

          },
          {
            name:'Employee Name',
            isSortable:true,
            mappingColumn : employeeName,
            isDropDown : true,
            dropDownConfig : {
              name : 'Employee Name',
              callBack : onChangeEmployeeName,
              options : [
                {
                  optionName: 'Harsha',
                  value : 'harsha'
                },
                {
                  optionName: 'Murugan',
                  value : 'murugan'
                },
                {
                  optionName: 'Yashwanth',
                  value : 'yashwanth'
                }                           
          },
          {         
            name: 'Employee Age',
            mappingColumn:'employeeAge'
          },
          {
            isRadio: true,
            name: 'Employee Gender',
            mappingColumn : 'employeeGender',
            radioConfig : {
              values:{
                  valueOne: male, 
                  valueTwo: female
              }
            callback: onChangeRadio
            }
          },
          {
            isAction: true,
            name : Action,
            mappingColumn:'action',
            actionConfigList: [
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
            ]
            }
           ]
       data : [
           {
             employeeName: 'Rocky', 
             employeeAge: 21, 
           },
           {
             employeeName: 'Nagu',
             employeeAge: 22, 
           }
         ]
       footer: [
         {
             textContent: 'Remarks',
             useInputBox : true,
             inputBoxConfig : {
                     type : 'Text',
                     placeholder : 'Enter Remarks',
                     value : '',
                     callBack: onChangeInputBox (function)  
              }
          },    
          {
             textContent: 'evaluated by',
          }
        ]
     sample usage:  <Grid header={header} data={data} footer={footer} />
        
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

1. Create a functional component for header.

    * create a file in control folder name it as GridHeader.component
    * create a functional component name it as GridHeader which is 
      of type const and export it.
    * destructure the props header and data.
    * Inside the return create header data based on header length so 
      use map function for create a header data,
      inside the map function create a div give a class anme as header-data
      check if header.isCheckable true then import input from control folder
      with props type, onChange for when select all checks whole data will 
      select. 
      example <Input type='checkBox' onchange={() => { header.callBack(data) }}
    *  Display the header.name it is a column name which is already formatted. 
    *  Sorting will also come here in future

    *  css : 
        Header Data have flex length which  is 1/header.length(overallColumn).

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
![](http://www.plantuml.com/plantuml/png/hLP1RzDC4BtxLypn-wGGE7D0XI9A3qYeKiM1SDZOatYfCsljZflst-FnJDUDun2AwAdnpZo_UUzDDXU9NUHkry1Lz1KKu1ek002-keZ4yEgT7ho5suImbN_tdcjO4RGnj0bgT1N6HUNOBJOXCCO2gIeAqBwn_oCcZbt9NKJW6hLTSFQrBsketJq-WS601WftZ7I5F23SuME2JGoxeVxxcn-2bZX41C_WIGluiKK86oW39Lu-9nQHAemts5EY7XRAY8uHxZtkOHDYJomqElEoWCFgusvhTh2Fhcqn2iAAXkx5DILVoTIA9ZJdoctykPS9vS_3QVygXRFg3B0YwmBGIZNAN39aTNT4cs9FNSe-7xlqUvmy7xgojWu14wUWIvwsJvnsheLDHoNxG8CoDPPtu3TFvpvToXEtRX1wQWX-ruOe_hOTzmrQlmuFHuIkfSAIgzMvLhMHQ2nM5EYoThH5SCpHhpl6z9z9kQzHI6KsC6NpFnHWBvfAOEvnZLPGXfuv8PsnmCX8dqb0ReSIa9rZwDceV16t-00Se1liBrr2S5GD8llKDkvHjy10HFWbFFkJDGMOKfd6UXpY85M2zZgh-PBrQ7nY2u203FQF_fktGkacx6TWxSHSjK_7IL_8wWzVIZdoMZb2p8Pz7cCv3p19kOuczTaZGJWCU4xtYaxbUqLS8nt4V0aZWt-Ix37OvnDjivwEyqbv9giCxrK3h3n3Y19KR53qktU-KGBF9oy37I9_SOpHk-RMN_TdoGGmE0EJDfbixH9M46ZyxWdhdrWoE2MH5L711gqQtzCTivXxjLF6d32OKsYEJz-AL4rCFBrfCUpJ42JbDdhhg1hmaeXAY1N-xTLabwiYgjwVz4cszSJsMPbgFpvGgegggvXlcrmpXHYPMPzkZNwGlHaJPCyybKrNuH303-5XvaAOlF1FT-NS7V226q3VVUO6wA6B2T7vFEZvifZrOYpxLeT6xLY20akD_eZBLNfUNFH8tQxv1G00)