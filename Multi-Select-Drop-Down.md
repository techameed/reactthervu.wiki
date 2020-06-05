# Event onLoad 
# Problem Statement:
    To create a page for multi-select dropdown

# MultiSelectDropDown Details:
    multi-select dropdown component
    @param - props
    props contain options,defaultValue.
    option: [
    ],
    defaultValue:
    Sample Usage : <Multi

# Jobs to be done:
    - Create a container for MultiSelectDropDown
    - Destructure the props option,defaultValue
    - Create a wrapper div for dropdown
    - Create a div to display the selected or default items with an arrow icon
    - Create a div to display the options list

# Create a container for MultiSelectDropDown
    File creation: 
      - create a file named as MultiSelectDropDown.container in Evaluator folder
      - create  a CSS file in the same location and name it as multiSelectDropDown
      - create a container for multiSelectDropDown and mange state 
      - create a isOpenDopDown set default as true.

# Destructure the props 
    const { options, defaultValues, className } = props

# Create a wrapper for dropdown 
    - create a div for dropdown which contain selected items and option give 
      a CSS class name as a drop-down.

# Create a div to display the selected or default items with an arrow icon.
    - Create a wrapper for selected-items and arrow, give a CSS class name as select
    - Create a div for selected items, give a CSS class name as selected-items 
    - Create a div for arrow and use material UI icon (Arrow Drop Down) 
      give a CSS class name as an arrow-icon.
    CSS : 
          select : width 100%, display flex,height 20%
          selected-items : width 95% 
          arrorw-icon : width 5%

# Create a div to display the options list
    - check if state.isOpenDropDown true then do below points
    - create a wrapper for options and give CSS class name as options-list
    - Use options.map function for iterate the options list then inside the map function 
      Import an Input checkbox give a CSS class name as a checkbox.
    - Next to the checkbox display the value inside the div and give CSS class name as a
      values

    CSS : 
          options-list: width  
# Sequence Diagram : 
![multiSelectDropDownOnLoad](https://user-images.githubusercontent.com/63367358/83887393-ff996580-a765-11ea-96c3-56769f5d41d8.png)

# Event onClick arrow 

# Problem Statement : 
    Create a onClick function   


    
    
