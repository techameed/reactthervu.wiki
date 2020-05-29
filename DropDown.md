# Heading
* Drop Down Component
* @param - props
* props contain id, value, onChange, option, isAllOptionNeeded
* sample props
    1. const id = "year";
    2. const value = "2018";
    3. const onChange = onBatchChange();
    4. const options = [2015, 2016, 2017, 2018]
                      
    5. const isAllOptionNeeded = {true}
* sample usage < DropDown id={id} 
                         value={value} 
                         onChange= {onChange} 
                         option={options} 
                         isAllOptionNeeded={isAllOptionNeeded}/>  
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
1. Properties **id**,**value**, **onChange**, **option** are assinged to props
const {
        id,
        value,
        onChange,
        option
      } = props;
### Get props and set props
1. Set values to **select** and **option** tag from destructured props in return()
2. Create a hidden option to represent what the drop down is inside drop down.
   
   * **<** option hidden **>** {Year} **<**/option **>**

2. Check list length 
3. If length is not equal to zero, then display list value else default value
    * 
       {
          option.length !== 0 ? option.map()(data => ( **<** option **>** {data} **<** /option **>**))
                              : ( **<** option **>** No data found **<** /option **>** )
       } 
       {
          isAllOptionNeeded ? ( **<** option **>** {"All"} **<** /option **>** ) : null
       }

### Sequence diagram
![](http://www.plantuml.com/plantuml/png/TSxFJeGm4CVnEq_nymQ9VpmJYvkiYJVVeTA19ROp3KoLXF3k0Ykh1_VKRwRDPteOrFQQWeVh9JhvucoDboLmLs7lLsBgk_ee8GeJAqe4-q43qa2G1ktv7lNbGICzEev9eJJgkupPLUlFdiMTEZVVJf_M9rfEuUF9Shjbr4vu_lT_9MYq8Nh24mRoL2iwPrOAcsH-GEoU-PLHOS8Pl_V4hPvmOmmUyRnFWurvaJkh5gP2Fgqr5mLAv6-2RTv8ObTWlkn_gB83iKl1VmC0)