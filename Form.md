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
              }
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

![onChangeForm](http://www.plantuml.com/plantuml/png/XPH9Rnix3CVlyoduy0v9WBpbKg0euY28cnH1qGLecrCkz0pj4I9HKudo0kJ3Lyl4Sfq9weCz5iaV_o8vlFA2JeBHO7dU8w_eLf7kckQ79mV_NCAjTGRUmGqBkVpdFGagxK4ntF4GfFW_FJqr3MhPOo2Vmnfr80_DR5OjircJ8m_m7qXWcGDK1yXZN9EjrQljgNq4wIcPLOUYBCFIEY1iUsWBVR43nMlxg7Zrx5RkT9-Gfml5NJHzfDrvqNQsp_8L7R7ChHainuUOy1ezTM0P74bmN5J1qbapXJvxO9W7bo10w_IzKLh3Wc10dq1YnnpGxfE87OKNUAwhbmW6wPqDgnu6PmV_RqBaDFwx_PRifpd56HYItdODSTVaBiHAtzVgn5gZbh4PzRnMjjO_3D56vIwv1w-MUq0dgWqQtTYqOzpT4Xpz3CfH1yg3k43dXRRfAG8TA4a6CeFi81BPoWF7iF6aKtxGk0DoBXeDUOyh0lGFVD5Q7O_-VdlzV_nSdkGn_Oo6mFSsw2wHO465StBnNtQ_d19eMUyqYP3RIwmtFjJPMXPKx7C4b90ebhIdQQ4lLNwfaHxG4Q3MTaFTbC3Q4ACuzy7WzlTXW5AhCesqROcoqrxDKNeuEIxG6FC9jye4CuB-gceE-Sh3WgBQBEUL38S9edTsjKjuytpdYfveXF8t1fMUwiA0APp1eBGzR9Jqi59huYBDrovCgxhZFBX0YVz2mv68UV1YJNr5NXdSDhlzyOsWhV9I9rijoqbyH6XHwmL6PefinuLHmiQ5KJOOTSTAnprKT2Le91r8ARFbuxEFkBmJe6ckuaym-XS0)