API list:  
1) 
**Validate user**
----
  Check if user's email/password is valid or not.

* **URL**

  /validateUser

* **Method:**

  `POST`
  
*  **URL Params**

   None

* **Data Params**

  **Required:**
 
   `email=[String]`  
   `password=[String]`

* **Success Response:** 
  *  **Content:**  
 `return response()->json(array(
                      'error' => false,
                      'content' => $email,
                      'status_code' => 200
                  ));`
 
* **Error Response:**

  * **Content:**  
  `return response()->json(array(
                'error' => true,
                'content' => null,
                'status_code' => 404
            ));`
