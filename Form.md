# Heading
* Form Component
* @param - props
* props contain field, value, onValidatedValuesCallback
* sample props
    1. const field = {

         name: {

             config: {

                       labelValue: "User Name",

                       placeholder: "Enter User Name",

                       type: "text",

                       key: "employeName",

                       bindingKey: "name"
              
             },
            
             validation: {
     
                           config: {
       
                                      required: true,
                
                                      isCustomValidationNeeded: true,
        
                                      customValidationCallBack: {
                                                   address: (e) => {
                                             //custom validation methods
                                                   }
                                      }
           
                                      isEmail: false,
       
                                      onlyLetter: true,
                      
                                      min: 5,
                       
                                      max: 12
            },
      
             message: {
                          required: "User Name should not be empty",
        
                          min: "User Name must contain minimum of 5 character",
        
                          max: "User Name should be within 12 character"
             }
     }
  }
 2. const value = {id: "10677", name: "Sai Ramya", year:"2019", batch: "B1" }
 3. const onChange = this.updateState()
 4. sample usage < Form field={field} 
                        value={value}
                        onChange={onChange}
                 />  
# Problem Statement:
     To create a form component
# Jobs to be Done:
     * Get props from parent component
     * Destructure props 
     * Set the values to Input Tag accordingly
# Sequence Diagram:
![onload Form](http://www.plantuml.com/plantuml/png/RLDDRnCn4BttLppb4f2AAf1wMP6g8Yq88LL85JtrugmdMLD_BFOixOhclpEsjo4i7DOPUzwyUUCyNoPMaGTdJvHbu6E83f6yfdW2V5KIyZguFdW9yEQY0XhS2WJhuBTcDqJ59dXm5yEmwz37q2SfVdv-bjK79aIpwnXXEoTiq0QV65j3LcE5N_SUNZb2KqAqfK7TMBKXUwViG0qMtn95t0XoSIgftggMkc15jEIkFKloRmIFVIvZUkAoVw1HjkHw6qOwe3R6Q-DtNqhIvrFS-ttE_5JMw3BcVvH5-Z6OIBe1nu4otAJra3YukqFP3P4-822GTWPOAsi_gFP1A7DQQHqffGQlw3LM5_NmxAnM7Sc18-w2Jbbe-KowTihO1bjbKn4Jl1qjCLDiNlJ16T_WF8TEFJLu-qwYVTbAKxMZsM175uxKXS5gR0YFXZlZfHXjfw9gcMAvHge25aK8RZC-so2NaEjvBA2YO35ZbCFiadDKlMbnK5YH4xImqLDBfANxGZ30Fg-ox0_EMwrmHKb6Rdc89DkJoTwJYniaLap2xsNYwi44vJKenX0HDj-fvJIhGeDFnDNa1QoFUaodgP8L3RD7KbGeoxWQlNAcnLOuZreKbwCvL16MVuo_18S9iOt1JPAFgZ_xVk2NrxayUXRBKopp6yY_HkTL7DSflwkSfMx6EHlwkjo9yTEbFHfhuPJnBDzqOPDtyaWWrNQLIseg_x-SLoQ9nX4AxrEl_0N8aYFFnLbpKX5NUmiFUJtzpPSI3ix-1W00)

![onloadForm](http://www.plantuml.com/plantuml/png/XPHBRzD04CVl_XI3EBIHIk62X51JLGqjgX0F2UYfbydk95vr7sPtDW-f7vvzfB59N953P7jc_l-VPyPx5HWzHwERtu4ylBc4M-SDV8GRo-JBpITYL3g0id1dkyYtYhGyRqfUdt_7i5PQfwoLUoHmjgJTeuuqQz4kwNJIF3qzDQXvD0ZDT9e2zHQcqwPu3Gm-4yCYbu6IW5R2AfSVOeYMn2DmIpci9B9o5XRE0w5eGLJr-RPYAhjyJgEUw7Ikh4oXBxGzAnvXidVvWPuipvpfd4qNoV0Q0ya43fuuUbkfOE6TsKlBWVRamS8i-gm2j2AxwzgSeCEGbTZjJ43iNTZjoAjw6KNWf0pSUXUNBNJUTU4yInIRyClzpF7JOZ41GzmwsP2LPGQfq_TzTrAlKVCuRT_UVWYnosarempYnPvtw5c9gD7l9dUqD0lmz2SgJn9K0FQHpghQkgKaw45n3f3fU0j9qJf-iBciFf4gT1gtGDwdeA4GS4c0uS5U2AVJezSVhj-bt-L9sUvlQ0X2wwAMMGdcL7LEBjwMzCinG6VrLXCp-JrY_yP3Jk4iexAXL40jIR2a0us37bD-xoi3e2T0hTsQv1XWFn2ZR9c3mSs_2m6rLtKbQIE8IjAUvi0UJWuRjAlvYXjbeja9lUffXlegm9mIRS5vmM5eaB9Bgbl0--TtxgL71g72ZK6bnwRGOIwtO9152sl5BIpLYcn52_qKngdkR5bSeAn_n700COk1dHbyF-EBAqhQVxy8sgZ0_MQhHNsIBX44QZt7f9ahHJqqQjd-qAYdhJmYhOTHvSgYIMc0KdShfEkGvEgvS9N-ej5_0G00)