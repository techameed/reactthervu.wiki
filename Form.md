# Heading
* Form Component
* @param - props
* props contain field, value, validatedFormValues, customValidation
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
 3. const customValidation = {
       password: (event) => { this.onCheckPasswordWithAtleastOneNumber(event) }
       name: (event) => { this.onCheckUserNameWithNoCaptialLetter(event) }
    }
      * customValidation is invoked only when isCustomValidationNeeded property in validation is true
 4. const validatedFormValues = this.updateState()
 5. sample usage < Form field={field} 
                     value={value}
                     validatedFormValues={validatedFormValues}
                     customValidatation={customValidatation}
               />  
# Problem Statement:
     To create a form component
# Jobs to be Done:
     * Get props from parent component
     * Destructure props 
     * Set the values to Input Tag accordingly
# Sequence Diagram:
[onloadForm]
![onloadForm](http://www.plantuml.com/plantuml/png/RLF1Jjmm4Btp5KzxsGizj1ANg22aXLQze4gedBYOP7RZrXwdzgGGbVttZkqGQDe3ncE_z-QDynQuJ6AYZDuXi0kc-nIYFpa1Z1CW5uZ47KKz-cfqAxlWXy2wmRkB2cXmgn3i0k_jOOn6R6187yDuw374C2GbFpy_wyf12D4UUa7OhmKRj86JO6_9TJZ7xti66qzDsQ4j-hLmve7SdN6ZNcw-9OguKU3cLAy6PrhgWrFFUdVDefT_8sGQCateIKhzWoOjoGykJBIWRAU7d2lSyp6V_3BETcMw_pYAz7EqaPGaSQGYa7PZak3l5jeDKRSWK23NtbZNO6zSAgJ0Rd8aekPVTE2jDZpBMs-U6hp_eBjZAIabSw2rWTS7GUh3w3ey41wjz9QLZBOtqRH2iOn9rS2c6C5jneE3P0hvGQOCgWusAqKzp1_n3DLlsYmEAtA65ZLwQeawxRvH373KDI_79HZdvxYYf2EtCaRIycHEtnoo1acCaEgpJbmZac2u0yKO8iB3TsebhLXey9caPh20kpSzvjDKnOg7LOQB2-C4LnCRRrliLVErHKqXceL5sBu6Smi9Cs8VWvyjls5_uM6Kbn_FzarijwVOvepc_xRBQ-1TR_XGDGjlfRaQ-hgyYUNvqHwjS_36ikZV_61pTl988DFsLKivLVzVpIkRrEC4WuzfC7m1SkI9fIHhBQhcQc_LqV6MptofnUZT7m00)

![onChangeForm](http://www.plantuml.com/plantuml/png/TPH9RzjC38Rl-XNyy1sI0EboAL0KSH34JOeSkW1jSyg5qL0MaLdK6OuT0_dndKMnNCNnmOP5yk4xBpcw289Uej7WxB97kw9h9gsQvdSW3s_EuTfv0v_WoWhvykSp2R8Em1Pkx12bvZyzFJKDQjbXe3o7DUf80Ph5Oeei5asftCD_8O6k5B02j6DTKw9JLjjJ-m3IKmwpGc5deNCU2DiUsag_tmBRjNjWktfEgsUwBLAEMPrMKISx_0_qP6NfpE0iMKcTBZ6GWaJt9D7RAWSwxym1vl79dOLbz1a2jCxV6zOQxWa631aaRkm1xQw9k55nXHT3WoGmIEzTNFKmU3U4jnbHfVzoFtFykBGu0KFIEzMGLKssFrjyEzcIJ4OjunIcvtDBi_5nI36gPydcl-xpW5wuZHhzEAqvxgO3JtyYUrB00SH7EgsqJKy9w84b1yWCieL4j4xkR2whJnI7GUCMoFiKD1G2hWWmtDcprcdduV-Fb-_Jv_oexEStD0IXTr6hJ4gELyxHsRkIVdv8eBDwgqc4_4xYTE9zdQspWcn3gO1QaiII3dHOw4kLtwVA0EW9K6kt8JKJE1k8OLlcOF3ntsM0wbNTHdfiYKhIJisiFHpD3Hfhlk8ZcsX6q7-Jcdq-X-HdKflblDPXlq7ABgckWm_FPvxG1mR1uSeWwqDJ632NMp0eRGyRbXvMl2PRfONv5EQgRcnPNA3CVw5X9c8PWpWpNP6T7eGMjRx7f2alVrlozg_4UClh-uRK73--F2eCk8D4sokl2n5GE7ISglDDXgQvI3_HwBy0)