## Event onLoad 
## Problem Statement:
     To create a page for multi-select dropdown

## MultiSelectDropDown Details:
     multi-select dropdown component
     @param - props
     props contain options,defaultValue.
     options:[
        {
          id:1,
          value:'Data Base',
          isChecked:false,
        },
        {
          id:2,
          value:'OOPS',
          isChecked:false
        },
        {
          id:3,
          value:'Java',
          isChecked:false
        },
     ],
     defaultValue: "Select the course "
     Sample Usage : <MultiSelectDropdown 
                      disable={true} 
                      defaultValue="Select the course names" 
                      options={this.state.options} 
                      optionHeight={'600px'}
                      callBack={this.callBack}
                    />

## Jobs to be done:
     - Create a container for MultiSelectDropDown
     - Create a wrapper div for dropdown
     - Create a div to display the selected or default items with an arrow icon
     - Create a div to display the options list

## Create a container for MultiSelectDropDown
     File creation: 
       - create a file named as MultiSelectDropDown.container in Evaluator folder
       - create  a CSS file in the same location and name it as multiSelectDropDown
       - create a container for multiSelectDropDown and mange state 
       - create a isOpenDopDown set default as false.
       - create a selectedItem set value as props.defaultValue
       - create a options set value as props.options 

## Create a wrapper for dropdown 
     - create a div for dropdown which contain selected items and option give 
       a CSS class name as a drop-down.

## Create a div to display the selected or default items with an arrow icon.
     - Create a wrapper for selected-items and arrow, give a CSS class name as select
     - Create a div for selected items and enter default value, give a CSS class name 
       as selected-items 
     - Create a div for arrow and use material UI icon (Arrow Drop Down) 
       give a CSS class name as an arrow-icon.
     CSS : 
           select : width 100%, display flex,height 20%
           selected-items : width 95% 
           arrorw-icon : width 5%

## Create a div to display the options list
     - check if state.isOpenDropDown true then do below points
     - create a wrapper for options and give CSS class name as options-list
     - Use options.map function for iterate the options list then inside the map function 
       Import an Input checkbox give a CSS class name as a checkbox.
     - Next to the checkbox display the value inside the div and give CSS class name as a
       values

     CSS : 
           options-list: width  
## Sequence Diagram : 
![multiSelectDropDownOnLoad](https://user-images.githubusercontent.com/63367358/83891000-2bb6e580-a76a-11ea-9a63-a8af7723df0e.png)


## Event onClick dropdown arrow icon

## Problem Statement : 
      Create a onClick function fordrop down arrow icon

## Jobs to be done : 
     - create a function and bind in the constructor.

## Implementation Plan : 
     - create a function name it as onToggleDropdown
     - change the isOpenDropdown to !isOpenDropdown  using set state.   

## Event onChange check box

## problem Statement 
    

   


    
    
