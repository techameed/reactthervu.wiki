# Heading
* Drop Down Component
* @param - props
* props contain id, value, onChange, option, isPlaceholderHidden
* sample props
    1. const id = "year";
    2. const value = "2018";
    3. const onChange = onBatchChange();
    4. const options = [2015, 2016, 2017, 2018]
    5. const isPlaceholderHidden= {true}
* sample usage 

  < DropDown 

             id={id} 

             value={value}
 
             onChange= {onChange} 

             option={options} 

             isPlaceholderHidden={isPlaceholderHidden}/>  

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
1. Properties **id**,**value**, **onChange**, **option**, **isPlaceholderHidden** are assinged to props
const {
        id,
        value,
        onChange,
        option,
        isPlaceholderHidden
      } = props;
### Get props and set props
1. Set values to **select** and **option** tag from destructured props in return()
2. Set props id, value, onChange to select
3. If length is not equal to zero, then map each data to <option> using map() and add key to each option

       {

         option.length !== 0 ? option.map()((data, index) => ( < option key={data} hidden={isPlaceholderHidden && index === 0 
         } > {data} < /option > ))

                              : ( < option > No data found < /option > )
       } 
### Sequence diagram
![](http://www.plantuml.com/plantuml/png/TSxFJeGm4CVnEq_nymQ9VpmJYvkiYJVVeTA19ROp3KoLXF3k0Ykh1_VKRwRDPteOrFQQWeVh9JhvucoDboLmLs7lLsBgk_ee8GeJAqe4-q43qa2G1ktv7lNbGICzEev9eJJgkupPLUlFdiMTEZVVJf_M9rfEuUF9Shjbr4vu_lT_9MYq8Nh24mRoL2iwPrOAcsH-GEoU-PLHOS8Pl_V4hPvmOmmUyRnFWurvaJkh5gP2Fgqr5mLAv6-2RTv8ObTWlkn_gB83iKl1VmC0)