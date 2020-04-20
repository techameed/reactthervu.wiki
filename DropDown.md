# Heading
* Drop Down Component
* @param - props
* props contain id, defaultValue, change, list
* sample props
    1. const id = "year";
    2. const value = "2018";
    3. const onChange = onBatchChange();
    4. const list = {
                         "year": [
                                   "2015",
                                   "2016"
                                 ]
                      }
* sample usage < DropDown id={id} 
                         value={defaultValue} 
                         onChange= {change} 
                         list={list} />  
# Problem Statement
To prepare drop down component
# Jobs to Done
1. Create Component **DropDown**
2. Destructure props
3. Get destructured props and set props
# Implementation Plan
### Create Component **DropDown**
1. Create dropDown.component.js
2. Create **DropDown** component 
3. Pass **props** to that component
### Destructure props
1. Properties **id**,**value**, **onChange**, **list** are assinged to props
const {
        id,
        value,
        onChange,
        list
      } = props;
### Get props and set props
1. Set values to **select** and **option** tag from props in return()
2. Check props.list length 
3. If length is not equal to zero, then display props.list value else default value
    * < select id={id}  value={defaultValue} onChange={props.change} >
       {
          list.length !== 0 ? list.map()(year/batch => (<option>{year/batch}</option>))
                            : (<option>No data found</option>)
       } 
     < select/>
