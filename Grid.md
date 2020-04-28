### Problem Statement:
1. To create a grid which can be used as generic component .
 
### Jobs to be done: 
1. create a functional component for grid.
1. Destructure the props
1. Get the keys from data.
1. Create a wrapper for grid and header.
1. Create a functional component for header.
     * Create header data based on keys length.
1. Create a functional component for rows. 
     * Create a list and listdata based on data length.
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
                         name: Select All, 
                         callBack: onChangeCheckBox,
                         mappingColumn : selectAll
                      }

    },
    {
     name:'Employee Name',
     isSortable:true,
     mappingColumn : employeeName

    },
    {
     name: 'Employee Age'
     mappingColumn:'employeeAge'
    },
    {
     isRadio: true,
     radioConfig : {
                    name: 'Employee Gender',
                    values:{
                            valueOne: male, 
                            valueTwo: female
                           }
                    mappingColumn : 'employeeGender',
                   }
                
                   
    },
    {
     isAction: true,
     actionConfigList: [
      {
       name: 'Edit',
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
      }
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
      }    
      {
        textContent: 'evaluated by',
      }

    ] 

sample usage:
      <Grid header={header} data={data} footer={footer} />
       
### Implementation:

1. Create a functional component for grid.
    * Name the functional component as Grid which is type of 
      const.
    * Export it as Default.

1. Then Destructure the props
    * Destructure the props header, data, footer.

1. Get the keys from data.
    * Create a variable keys.
    * with of type const and assign.

1. Create a wrapper for grid and header.
    * Pass a props to header component of type const {header, 
      data} = props;
    * Create a method Object.Keys(); which returns an array of 
      the given object which is of type const.
    * Then return the wrapper with div as classname grid and 
      for header div as classname header
    * Export default grid

1. 
    5.1 
    Create a header data based on keys length.
    * create a map function which passes key to index
    * If sorting is needed we return the sorting here.
    * In return create a div with class name header-data and 
      give style as flex based on keys length
    * In this case if header is checkable create a checkbox as 
      input type and create event handler as onChange.
    * Give Regex pattern to header name to display as uper 
      case based on the input given
CSS:
    * In header-data css class give display as flex.
    * Override the flex property with keys length.  

1. Create a functional component for rows
    * Name the functional component as RenderRow which is of 
      type const passes props 
    * In return create a div with className list-data by 
      adding style as flex based on keys length
    * key={index}
    * If header index ischeckble it calls the event handler 
      and the data is based on the key.
    * export default RenderRow.

1.  
    6.1 
    Create a list and listdata based on datalength.
    * Create the map function to map data to rows index
    * In return create a div with classname list and index as 
      a key
    * Then RenderRow with header as header, index as keys, row 
      as data, keys as keys and close the particular div 
CSS:
    * In list-data css class have display flex.
    * override the flex property with data length.

1. Create a footer list data based on footer length.
    * Create the map function to map footer length to rows
    * return, create a div with className list-no-flex
    * Then, RenderRow with footer as footer, index as key 
      rows as data, keys as keys and close the particular div
    * export default Grid.
CSS:
    * Footer contains no flex.
     
   
    
      




































































































### Sequence Diagram : 
![](http://www.plantuml.com/plantuml/png/SoWkIImgAStDuGf8B4hDAr7GjLDmByfCKR1IS2vAJIn9LKW7yO9I2qjJYqkuG5909K1-NafgKL1-UJ5GeNjgNceHI2c83rUAK08t4rDfSK5-Nd4gt5Y86r3jHgXo09e8T2a0z)