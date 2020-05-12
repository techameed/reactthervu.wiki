# Heading
* Form Component
* @param - props
* props contain field, button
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
 3. const customValidation = this.onCheckPasswordWithAtleastOneNumber()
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
![onloadForm](http://www.plantuml.com/plantuml/png/RLD1Jzmy4BtpAvvosGlVuQl49Ie8QQ5LBwWIAYSk9fbiNDdZr9uKLcN_UyTs2B3bWF7Oxxrvuxm5BfEOABDt2Eo2wR-4w4zE0EC4o0KYSKzHZxuRtSes-2cmRl3VHGMqk5K8je47kvkZ4HiOCiOmxqPCCKn9oS_Fpxfo44Aqkr4GXcF15btW91WikHxd-7FFOEEfBJjqHRyMpZoGkpDkrilcHwA86mKsfterETFH69nwrhjh5hryZv3zb6b2Jr9gssl5-HRtVCWdluspVPdZWzwHViqsaf8apbG4qdPE4lpTIhiXwbS42kJQ6-jQ3CQbGWhizev4rEQB3hpLXcTvwyrJY_y_wUvGIah9xEZOmEleI6EONOy7mgELqRAIqOqccauxb36f6cYA4TncF3X8ff2VP9z1rK5pfAY7-NETeVfDpUgm8XTeKQEdJcVNxerYW4DUTJci4JW_nnKb7RcJEPAM9qlEbZYrI6A4L9zruXg61CCzACOG4Hv-KYVfY8KMNqbgsWguVzDZEKrLh7fubrOzM29_jMVZROT1DLzRrBoXNLc4pMi4Dv2m88OO_6Bv3ViRJxEy_4msRmAwESKcfp7_jtrU0sz7mxkgMNaVQov3NvStiRmysgDr3jvO5lrR7cp9JXu9PBgnQYcdwl-hUMMJUjp3u7EQ35-077bYASaw5bLpjRVgw7ZhPxxKOlRkBm00)

![onChangeField](http://www.plantuml.com/plantuml/png/TPDDJnin48Rl-okcwW6GwCUbKbKHXA2buj0FgIqdBiFk93l27c_jSK8aVdozzXAdiEIGA9wPPrw_CpuBYbwZDU3aeaTPqIMJwPhcJo0FRqxXqdaBd-2BAFdyvpCfiWd00bSoH2tv3myFJOD6TnZ8vx164ob0irZKo6BHvCez_5TIMEO2xW1bgcjoj6QrFRLte3sDOUvGsGaidGV2jeUsq6-tmB9sToohnxHof-iivP2xuoBgQ8V_YPv4BvmTd91ewdIEWJf8T4yQlHGviFJEpZ0FZsu4Bg8V8K3hyNl3ni0jmO1X1AcRUa2xQw9kKbpWsT2W2GpQUnTNFGpU3U7jY2ZIVxjVO_mmjpW2IzgxhY7fccn_ilYwsh9Ov76KATJpQcarFWufHkKksVmNVHxGAxVHe9-czHHtjGHFVoDxwe03g8zqN6YRdXBG0-iO83le5X9HdDx8M5PEEWw3mIsGzobeAGHS4M2uaPFMcNJq-kFv-_GvFSZx-HqjGUXTDDr8IeuNpi79kvn-EYVGYTaQKYM_arXllA-pTQB84d85b98abaoWUQ7FLVwebG7G4w0nRaFTdC0w4CkIvs3n_lzbWE9LsKQwRuboqaxDa_PmyDIWgUORthEDTWAzgchs-HoIdqbjblD2X_q6AJkdkYLyUBnpHSyCWYoocPl1W6EnW4LjUzYmzh3YDKaH5keCvZLTILxRmd-ce4gOtdRfpijnDdiBN-OLK3aicV8xWwOvIp_Hcdy0)