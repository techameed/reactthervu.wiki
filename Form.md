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
 3. const validatedFormValues = this.updateState()
 4. sample usage < Form field={field} 
                     value={value}
                     validatedFormValues={validatedFormValues}
               />  
# Problem Statement:
     To create a form component
# Jobs to be Done:
     * Get props from parent component
     * Destructure props 
     * Set the values to Input Tag accordingly
# Sequence Diagram:
![onloadForm](http://www.plantuml.com/plantuml/png/RLF1Jjmm4Btp5KzxsGizj1ANg22aXLPL9LG9bHCNRpAxSMkFKtjIYCh-UyTs27JB0UFnlFVyndaBN2OnKKRl4DW5qtqAqP-S0CO9a0j4uewY7dqpkfLDy4DWtU3THGKqk5K8De5tTZz68pOmf8zXtFSOOXYIaf-UddJb88HezxqWx8u56xI1as1doNKunvzx1XjFJTcXBVgrS6PBxiwuKPkhxuaYRXIuEjNMu4nBVN3gMNlNBDhy5o7Ja6b2ZrBgdpHfINvmOQ85jRNSMTv_BKtEfxZdG-xyDivsPSetd4NwDTf8NGE98sMuJPinIV1t2-s6g5iGA91hRwnhi3Ck5L9WDpaIqI6UTU2jNdYMjzuyDdZ_GNU7Kb9APa_71buU1gaFe-km9JnOwIqh6Mrlecc5OXcNge5LCOBRZ0S7oHJoWqmPL1siZXJrC7_CCrI_QRKuhCWPMjJeiINgzFQLOe23hdavB04vFySL9HsvbJ6IbYTp2kUmDKXYX5IVTU8QbGJ37IZ6416sFwYLTCH2WyyaDOi5tBswOpvDLQnuECfoSM6Su6fYussBdMg-N57JY6PX4TOl0Lr3mepOnU1dow_ONtWOvVb7j7uLt_KfrZch-R_jyXfuqnlULytAUrjp7lgwl8db-T4Uh7FmnhBet_nWStRoI23JzbLBELN_VyqhczJZ18EFQJ1y0NBaYQKawrXKpTMxLOUuMpxpfHQZTty1)

![onChangeForm](http://www.plantuml.com/plantuml/png/XPH9Rnix3CVlyoduy0v9WBpbKg0euY28cnH1qGLecrCkz0pj4I9HKudo0kJ3Lyl4Sfq9weCz5iaV_o8vlFA2JeBHO7dU8w_eLf7kckQ79mV_NCAjTGRUmGqBkVpdFGagxK4ntF4GfFW_FJqr3MhPOo2Vmnfr80_DR5OjircJ8m_m7qXWcGDK1yXZN9EjrQljgNq4wIcPLOUYBCFIEY1iUsWBVR43nMlxg7Zrx5RkT9-Gfml5NJHzfDrvqNQsp_8L7R7ChHainuUOy1ezTM0P74bmN5J1qbapXJvxO9W7bo10w_IzKLh3Wc10dq1YnnpGxfE87OKNUAwhbmW6wPqDgnu6PmV_RqBaDFwx_PRifpd56HYItdODSTVaBiHAtzVgn5gZbh4PzRnMjjO_3D56vIwv1w-MUq0dgWqQtTYqOzpT4Xpz3CfH1yg3k43dXRRfAG8TA4a6CeFi81BPoWF7iF6aKtxGk0DoBXeDUOyh0lGFVD5Q7O_-VdlzV_nSdkGn_Oo6mFSsw2wHO465StBnNtQ_d19eMUyqYP3RIwmtFjJPMXPKx7C4b90ebhIdQQ4lLNwfaHxG4Q3MTaFTbC3Q4ACuzy7WzlTXW5AhCesqROcoqrxDKNeuEIxG6FC9jye4CuB-gceE-Sh3WgBQBEUL38S9edTsjKjuytpdYfveXF8t1fMUwiA0APp1eBGzR9Jqi59huYBDrovCgxhZFBX0YVz2mv68UV1YJNr5NXdSDhlzyOsWhV9I9rijoqbyH6XHwmL6PefinuLHmiQ5KJOOTSTAnprKT2Le91r8ARFbuxEFkBmJe6ckuaym-XS0)