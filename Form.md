# Heading
* Form Component
* @param - props
* props contain field, button
* sample props
    1. const field = [{
                      "name": "id",
                      "labelValue": "Employee Id",
                      "type": "number",
                      },
                      {
                      "name": "name",
                      "labelValue": "Employee Name",
                      "type": "text",
                      }
                     ]
    2. const button = [
                       {
                        "type": "button",
                        "value": "Delete"
                        }, 
                       {
                        "type": "button",
                        "value": "Cancel"
                        }, 
                        {
                        "type": "submit",
                        "value": "Submit"
                        }, 
                      ]
* sample usage < Form field={field} 
                      button={button}
               />  
# Problem Statement:
     To create a form component
# Jobs to be Done:
     * Get props from parent component
     * Destructure props 
     * Set the values to Input Tag accordingly
# Sequence Diagram:[Form]
![Form](http://www.plantuml.com/plantuml/png/VLDBIoG_4B_xAUf_YiBylRii8hYw2C8AWlTCTtLtC8ycLL7yzbkfzDZIpiv19qdLxr6FlY6scKlmPzOptASS86FiCPyzMJdmRGfpYdA0_wzR-0SyImBSfZYuiMJBBaNWAQSoJZ3dDDEPvgtvlv5R0Am0UoJEfUEIyV1AC3ZqFUrWNvXJ_2Huj7lqml0W9ZAtgvAe1UFh_SNwWWOuBU52BeuGx7n-0KDEeN6lfXxYN7ZbRDULCzg0PWU6FsRzJV5sid5KXPPyMc4j-oxdbC558BQCyEwy5v2BB7-06Wn8P4U4GSvekwan2QOfRHb_EPgz_S0UBFoasSPhG8y18mixJnjIjQRQszfRgQtNq7qT99seikKl8nO2tPWKxwjb7K9hrFd5Dziuk8X7KzVAcsYdxpgEsH8j_QWpgSOSNswu1NQSbr38Iguh36yIKVpXeR6s0YNnMNjKAre_0YhxuFYVbJnhUF4_rE0nOskQYs_f5QiJrujOpP4-WMh2f-XB2xiKlxDji3iOSIc4laowVM7gKW3PsRr7CBeNPDIidh_H3uVD8x3QxfsC0hlNfNTTqgqbID5_W4TcpAHQDDiE0JqXz6qxDrje2SoVYdfKb3afhKD_Jxa_o7kC8qyrTdLAn3mjk0E0fbI4SuzmTLen0WRh_45lJkHg_y7S6AtFN9fBGQm10GL7mR80Uk09uwSdyn1rI71NAVypkb8tygy4_nS0)