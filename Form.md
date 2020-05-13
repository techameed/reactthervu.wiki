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
      id: "name"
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
 3. const customValidation = () => {
       this.onCheckPasswordWithAtleastOneNumber() 
       this.onCheckUserNameWithNoCaptialLetter()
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

![onChangeField](http://www.plantuml.com/plantuml/png/TPDDJnin48Rl-okcwW6GwCUbKbKHXA2buj0FgIqdBiFk93l27c_jSK8aVdozzXAdiEIGA9wPPrw_CpuBYbwZDU3aeaTPqIMJwPhcJo0FRqxXqdaBd-2BAFdyvpCfiWd00bSoH2tv3myFJOD6TnZ8vx164ob0irZKo6BHvCez_5TIMEO2xW1bgcjoj6QrFRLte3sDOUvGsGaidGV2jeUsq6-tmB9sToohnxHof-iivP2xuoBgQ8V_YPv4BvmTd91ewdIEWJf8T4yQlHGviFJEpZ0FZsu4Bg8V8K3hyNl3ni0jmO1X1AcRUa2xQw9kKbpWsT2W2GpQUnTNFGpU3U7jY2ZIVxjVO_mmjpW2IzgxhY7fccn_ilYwsh9Ov76KATJpQcarFWufHkKksVmNVHxGAxVHe9-czHHtjGHFVoDxwe03g8zqN6YRdXBG0-iO83le5X9HdDx8M5PEEWw3mIsGzobeAGHS4M2uaPFMcNJq-kFv-_GvFSZx-HqjGUXTDDr8IeuNpi79kvn-EYVGYTaQKYM_arXllA-pTQB84d85b98abaoWUQ7FLVwebG7G4w0nRaFTdC0w4CkIvs3n_lzbWE9LsKQwRuboqaxDa_PmyDIWgUORthEDTWAzgchs-HoIdqbjblD2X_q6AJkdkYLyUBnpHSyCWYoocPl1W6EnW4LjUzYmzh3YDKaH5keCvZLTILxRmd-ce4gOtdRfpijnDdiBN-OLK3aicV8xWwOvIp_Hcdy0)