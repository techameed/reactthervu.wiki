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
# Sequence Diagram:
![Form](http://www.plantuml.com/plantuml/png/xP91Jm8n48Nl-oicND04uzq8GK4JJXuWthlR9pHsfvjs2Z64_sxBka3KH2vwyjBCPAPllfcySH3b9TQsU3ROBBmo3D3LY1wTh-c6dhYofdgbEwsxudqKSKn5xZZfd2A8ZvL43sgyQm8P5aSl1bOFQArin80SJrQAboagzogBjoR5gXBZE5VdiQoDv6WA2y5Xo8oRA6dAh6wSbuzqubB6O2aAPONc498LsbdXCr-kwYEZFeLivHHhigg4fHWCBwbMpSNb5u80eTisaKHFG-g5FNMl7JpSjkliyhBvTiDjjzVkUdIEd4V0GQrVAQvW-sTztHwlkkl-QrW8-aUQxhQ9XZR6MYf1AwCrc4eLe5FdNgy0w-87Mpne8x_cY_QE_nRu6mjav3M-iS0uFR6sxm00)