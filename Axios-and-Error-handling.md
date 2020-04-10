PROBLEM STATEMENT
	To make axios calls(get, post, delete) and to handle errors.
	
JOBS TO BE DONE
	To fetch data from the server.
	To post a particular data to the server after updating.
	To delete particular data.
	To handle errors.
	
1.On fetching the data from the server
	POSSIBILITIES
		(import axios)
		1.1. correct url
				use "get" method provided by axios which takes "url" as parameter. 
				the get request given from the react application(THERVU) has to give data from the backend(response). 
		1.2. incorrect url
				use "get" method provided by axios which takes "url" as parameter. 
				the get request does not give the values from backend because of incorrect url
				, and this error has to be caught and send the user a message that "something has gone wrong".
		1.3. data available in db
				The data must be prepopulated from the db.
		1.4. data not available  in db
				when the data is not available then send the user a message stating "no records found".
				
2.On posting a particular data to the server after updating 
	POSSIBILITIES
		(import axios)
		1.1. correct url
				use "post" method provided by axios which takes "url" as parameter. 
				the post request given from the react application(THERVU) has to update a partiular data. 
		1.2. id available in db
				The datas available in the id must be updated in backend.
		1.3. idnot available  in db
				when the id is not available then send the user a message stating "no records found". 
				
3.On deleting a particular data  
	POSSIBILITIES
		(import axios)
		1.1. correct url
				use "delete" method provided by axios which takes "url" as parameter. 
				the delete request given from the react application(THERVU) has to delete a partiular data. 
		1.2. id available in db
				The id must be deleted in backend (which must be a soft delete).
		1.3. id not available  in db
				when the id is not available then send the user a message stating "no records found".
				
4.On handling errors
	POSSIBILITIES
		1.1. catch the error
				catch the errors that can be handled and give respecting messages to the user.
		1.2. network error
				give the user a message stating "connection lost".
		1.3. server error
				give the user a message stating "server error".
		