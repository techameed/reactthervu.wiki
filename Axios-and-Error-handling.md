###  PROBLEM STATEMENT
    To write a wrapper for axios and error handling component for handling errors.
###  JOBS TO BE DONE
    * Create a wrapper for "axios" and add interceptors.
    * Create a wrapper for "error handling" for handling errors from the response of the api. 
### IMPLEMENTATION PLAN
    1. create a wrapper for axios
        * The axios file is located at app level and the file is named as "app.axios.js".
        * Axios is a third party library, so install axios in our react application(npm install axios --save).
        * The axios have the following functionalities 
                          1.1. get -> gets the data from the server
                          1.2. post -> posts the data to the server after the user updates a particular data.
                          1.3. delete -> delete a particular data that the user selects.
       * use of interceptors here is to manage different urls.
       * interceptor is added in other js file.
       * axios.create will create a instance of axios and each url is stored in constants namely
                          1.4. admin
                          1.5. trainee
                          1.6. evaluator
       * export the constants above and import it wherever there is an axios call.
    2. create a wrapper for error handling
        * The error handling file is located at app level and the file is named as "error.boundary.js". 
        * error.boundary.js uses "componentDidCatch()" life cycle method to handle errors. 
          It works as like try catch.
          This life cycle method is invoked with an error and info parameters that contain more context on the throw 
          error.
        * The errors are handled here and the user is given a message regarding what the error is.
        * If a input field is left empty and if the user does a click action then the error must be shown below the input 
          field in red color.   