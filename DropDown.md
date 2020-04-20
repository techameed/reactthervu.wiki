# Problem Statement
To prepare drop down component
# Jobs to Done
1. Create Component **DropDown**
2. Get props and place props
# Implementation Plan
### Create Component **DropDown**
1. Create dropDown.component.js
2. Create **DropDown** component 
3. Pass **props** to that component
### Get props and set props
1. Set values to **select** and **option** tag from props in return()
<select id={props.id}  value={props.previousYear/previousBatch} onChange={props.change} >
{
   props.detail.map()(year/batch => (<option>{year/batch}</option>))
}
<select/>
