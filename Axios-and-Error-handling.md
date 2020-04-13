###  PROBLEM STATEMENT
    To write a wrapper for axios and error handling component for handling errors.
###  JOBS TO BE DONE
    * Create a wrapper for "axios".
    * Create interceptors.
    * Create a wrapper for "error handling" for handling errors from the response of the api. 
### IMPLEMENTATION PLAN
    1. create a wrapper for axios
      
        * The axios file is located at app level and the file is named as "app.axios.js".
        * Axios is a third party library, so install axios in our react application
          (npm install axios --save).
        * The axios have the following functionalities 
                          1.1. get 
                          1.2. post 
                          1.3. delete 
        * componentDidMount() lifecycle is used.
        * state has a property named "datas".
        * update state(in componenDidMount()) when it returns a response.
        * render the output.

      2. Create interceptor
       * interceptors manage different urls.
       * interceptor is added in role.baseURL.js file.
       * axios.create will create a instance of axios 
       * each url is stored in constants namely
                          2.1. admin
                          2.2. trainee
                          2.3. evaluator
       * export the constants above.
    

      3. create a wrapper for error handling
        * The error handling file is located at app level and the file is named as "error.boundary.js". 
        * error.boundary.js uses the following lifecycles
                          3.1 "componentDidCatch(error, info)" 
                          3.2  static method "getDerivedStateFromError(error)". 
        * Show user end messages.
        * Error messages are dialogues, should appear with a OK button.
        