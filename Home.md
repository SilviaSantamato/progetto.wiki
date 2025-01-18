Welcome to the progetto wiki!

**endpoints:**

  _POST - https://q75hjgepsi.execute-api.us-east-1.amazonaws.com/dev/users/createUser_

		headers:
		                 Content-Type : application/json
		request:
				 {
				   "userId": "1", #string
				   "name": "Silvia", #string
				   "data": { 
                                              #you can put in here whatever json map you like,
                                              #accepting plain, nested, null and empty fields 

                                    } #THIS FIELD IS OPTIONAL
				 }



   _GET - https://q75hjgepsi.execute-api.us-east-1.amazonaws.com/dev/users/getUserById/{userId}_
		
		response:
				 {   
				     "userId": "1"
				     "name": "Silvia",
				     "data": {
				         "fine": "?",
				         "lettere": [
				             "a",
				             "b"
				         ],
				         "mimmo": "mimmi",
				         "numeri": [
				             1,
				             2,
				             3
				         ],
				         "oggetti": {
				             "altrecose": [
				                 "brutte",
				                 12
				             ],
				             "cose": "belle",
				             "problema": {
				                 "problemi": [
				                     {
				                         "idProblema": 1,
				                         "nomeProblema": "prob"
				                     },
				                     {
				                         "idProblema": 2,
				                         "nomeProblema": "prob1"
				                     },
				                     "funzionera",
				                     3
				                 ]
				             }
				         },
				         "provaNulla": null,
				         "provaVuota": {},
				         "provina": true
				     }
				 }
				
