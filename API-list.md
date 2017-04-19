API v1 list:  
# [USER GROUP]   
**1) Validate user**
----
  Check if user's email/password is valid or not.

* **URL**

  /api/v1/user/validate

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
                      'content' => $userInfo,
                      'status_code' => 200
                  ));`
 
* **Error Response:**

  * **Content:**  
  `return response()->json(array(
                'error' => true,
                'content' => null,
                'status_code' => 404
            ));`
 
**2) Get user info by Id**
----
  Get user information by user id.

* **URL**

  /api/v1/user/view/{id}

* **Method:**

  `GET`
  
*  **URL Params**
   **Required:**
   `id=[Integer]`

* **Data Params**

  None

* **Success Response:** 
  *  **Content:**  
 `return response()->json(array(
                      'error' => false,
                      'content' => $userInfo,
                      'status_code' => 200
                  ));`
 
* **Error Response:**

  * **Content:**  
  `return response()->json(array(
                'error' => true,
                'content' => null,
                'status_code' => 404
            ));`  

**3) Change User's password**
----
  Change user's password

* **URL**

  /api/v1/user/changePassword

* **Method:**

  `POST`
  
*  **URL Params**
   None

* **Data Params**

  **Required:**
   `email=[String]`
   `currentPassword=[String]`
   `newPassword=[String]`

* **Success Response:** 
  *  **Content:**  
 `return response()->json(array(
                      'error' => false,
                      'content' => 'Succeeded',
                      'status_code' => 200
                  ));`
 
* **Error Response:**

  * **Content:**  
  `return response()->json(array(
                'error' => true,
                'content' => 'Failed',
                'status_code' => 404
            ));`  

**4) Forgot password**
----
  Forgot password.

* **URL**

  /api/v1/user/forgotPassword

* **Method:**

  `POST`
  
*  **URL Params**

   None

* **Data Params**

  **Required:**
 
   `email=[String]`  

* **Success Response:** 
  *  **Content:**  
 `return response()->json(array(
                      'error' => false,
                      'content' => 'SMS has been sent!',
                      'status_code' => 200
                  ));`
 
* **Error Response:**

  * **Content:**  
  `return response()->json(array(
                'error' => true,
                'content' => 'This email does not exist!',
                'status_code' => 404
            ));`
 
**5) Check reset password code**
----
  Check if inputted reset password is correct or not.

* **URL**

  /api/v1/user/checkResetCode

* **Method:**

  `POST`
  
*  **URL Params**

   None

* **Data Params**

  **Required:**
 
   `email=[String]`  
   `confirmCode=[String]` 

* **Success Response:** 
  *  **Content:**  
 `return response()->json(array(
                      'error' => false,
                      'content' => array('reset_password_token' => $user->reset_password_token),
                      'status_code' => 200
                  ));`
 
* **Error Response:**

  * **Content:**  
  `return response()->json(array(
                'error' => true,
                'content' => 'Wrong',
                'status_code' => 404
            ));`
 
**5) Set new password for user**
----
  Set new password for user after password reseted.

* **URL**

  /api/v1/user/newPassword

* **Method:**

  `POST`
  
*  **URL Params**

   None

* **Data Params**

  **Required:**
 
   `email=[String]`  
   `newPassword=[String]` 
   `resetPasswordToken=[String]` 

* **Success Response:** 
  *  **Content:**  
 `return response()->json(array(
                      'error' => false,
                      'content' => 'Succeeded',
                      'status_code' => 200
                  ));`
 
* **Error Response:**

  * **Content:**  
  `return response()->json(array(
                'error' => true,
                'content' => 'Failed',
                'status_code' => 404
            ));`
 
# [SCHEDULE GROUP]
**1) Get Schedule by id**
----
  Get schedule by schedule's id

* **URL**

  /api/v1/schedule/{id}

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `id=[Integer]`

* **Data Params**

  None

* **Success Response:** 
  *  **Content:**  
 `return response()->json(array(
                      'error' => false,
                      'content' => $scheduleInfo,
                      'status_code' => 200
                  ));`
 
* **Error Response:**

  * **Content:**  
  `return response()->json(array(
                'error' => true,
                'content' => null,
                'status_code' => 404
            ));`  

**2) Get Schedule list by user's id**
----
  Get schedule list by user's id

* **URL**

  /api/v1/schedule/user/{userId}

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `userId=[Integer]`

* **Data Params**

  None

* **Success Response:** 
  *  **Content:**  
 `return response()->json(array(
                      'error' => false,
                      'content' => $scheduleList,
                      'status_code' => 200
                  ));`
 
* **Error Response:**

  * **Content:**  
  `return response()->json(array(
                'error' => true,
                'content' => null,
                'status_code' => 404
            ));`  
 
**3) Get user incoming schedule**
----
  Get user incoming schedule by user's id

* **URL**

  /api/v1/schedule/incoming/user/{userId}

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `userId=[Integer]`

* **Data Params**

  None

* **Success Response:** 
  *  **Content:**  
 `return response()->json(array(
                      'error' => false,
                      'content' => $schedule,
                      'status_code' => 200
                  ));`
 
* **Error Response:**

  * **Content:**  
  `return response()->json(array(
                'error' => true,
                'content' => null,
                'status_code' => 404
            ));`  

**4) Start schedule**
----
  Start schedule.

* **URL**

  /api/v1/schedule/start
* **Method:**

  `POST`
  
*  **URL Params**

   None

* **Data Params**

  **Required**
  `scheduleId=[Integer]`
  `deviceId=[String]`

* **Success Response:** 
  *  **Content:**  
 `return response()->json(array(
                      'error' => false,
                      'content' => 'Succeeded',
                      'status_code' => 200
                  ));`
 
* **Error Response:**

  * **Content:**  
  `return response()->json(array(
                'error' => true,
                'content' => 'Failed',
                'status_code' => 404
            ));`  

**5) Complete schedule**
----
  Complete schedule

* **URL**

  /api/v1/schedule/complete
* **Method:**

  `POST`
  
*  **URL Params**

   None

* **Data Params**

  **Required**
  `scheduleId=[Integer]`
  `deviceId=[String]`

* **Success Response:** 
  *  **Content:**  
 `return response()->json(array(
                      'error' => false,
                      'content' => 'Succeeded',
                      'status_code' => 200
                  ));`
 
* **Error Response:**

  * **Content:**  
  `return response()->json(array(
                'error' => true,
                'content' => 'Failed',
                'status_code' => 404
            ));`  

**6) Cancel started schedule**
----
  Cancel started schedule.

* **URL**

  /api/v1/schedule/cancel
* **Method:**

  `POST`
  
*  **URL Params**

   None

* **Data Params**

  **Required**
  `scheduleId=[Integer]`
  `deviceId=[String]`

* **Success Response:** 
  *  **Content:**  
 `return response()->json(array(
                      'error' => false,
                      'content' => 'Succeeded',
                      'status_code' => 200
                  ));`
 
* **Error Response:**

  * **Content:**  
  `return response()->json(array(
                'error' => true,
                'content' => 'Failed',
                'status_code' => 404
            ));`  

**7) Insert schedule active**
----
  Insert schedule active data

* **URL**

  /api/v1/scheduleActive/insert

* **Method:**

  `POST`
  
*  **URL Params**

   None

* **Data Params**

  **Required:**
 
   `scheduleId=[Integer]`
   `locationLat=[Double]`
   `locationLong=[Double]`
   `speed=[Double]`
   `deviceId=[String]`

* **Success Response:** 
  *  **Content:**  
 `return response()->json(array(
                      'error' => false,
                      'content' => 'Succeeded',
                      'status_code' => 200
                  ));`
 
* **Error Response:**

  * **Content:**  
  `return response()->json(array(
                'error' => true,
                'content' => 'Failed',
                'status_code' => 404
            ));`  

**8) Get vehicle nearby**
----
  Get vehicle nearby.

* **URL**

  /api/v1/vehicle/nearby/{locationLat}/{locationLong}/{distance}

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `locationLat=[Double]`
   `locationLong=[Double]`
   `distance=[Double]`

* **Data Params**

  None

* **Success Response:** 
  *  **Content:**  
 `return response()->json(array(
                      'error' => false,
                      'content' => $jsonData,
                      'status_code' => 200
                  ));`
 *  **Example response:**  
 `{"error":false,"content":[{"schedule_id":2,"location_lat":16.324523,"location_long":105.358457,"maxDate":"2017-03-12 19:21:43","distance":10258.953707290686,"driver_name":"tuan","driver_phone":"0969456713"},{"schedule_id":1,"location_lat":15.343267,"location_long":106.123455,"distance":10360.414509312437,"driver_name":"tri","driver_phone":"0964100192"}],"status_code":200}`
* **Error Response:**

  * **Content:**  
  `return response()->json(array(
                'error' => true,
                'content' => 'Failed',
                'status_code' => 404
            ));`  


# [WARNING GROUP]
**1) Get warning type list**
----
  Get warning type list

* **URL**

  /api/v1/warningTypes

* **Method:**

  `GET`
  
*  **URL Params**
 
   None

* **Data Params**

  None

* **Success Response:** 
  *  **Content:**  
 `return response()->json(array(
                      'error' => false,
                      'content' => $warningTypeList,
                      'status_code' => 200
                  ));`
 
* **Error Response:**

  * **Content:**  
  `return response()->json(array(
                'error' => true,
                'content' => null,
                'status_code' => 404
            ));`  

**2) Create warning**
----
  Create new warning

* **URL**

  /api/v1/warning/create

* **Method:**

  `POST`
  
*  **URL Params**

  None

* **Data Params**

   **Required:**
  `userId=[Integer]`
  `warningTypeId=[Integer]`
  `locationLat=[Double]`
  `locationLong=[Double]`
  `description=[String]`
  `startTime=[Timestamp]`
  `endTime=[Timestamp]`

* **Success Response:** 
  *  **Content:**  
 `return response()->json(array(
                      'error' => false,
                      'content' => $createdWarning,
                      'status_code' => 200
                  ));`
 
* **Error Response:**

  * **Content:**  
  `return response()->json(array(
                'error' => true,
                'content' => "Failed",
                'status_code' => 404
            ));`  

**3) Searching warning**
----
  Search warning by location and radius

* **URL**

  /api/v1/warning/search/{locationLat}/{locationLong}/{distance}

* **Method:**

  `GET`
  
*  **URL Params**

  None

* **Data Params**

   **Required:**
  See URI above

* **Success Response:** 
  *  **Content:**  
 `return response()->json(array(
                      'error' => false,
                      'content' => $warningList,
                      'status_code' => 200
                  ));`
 
* **Error Response:**

  * **Content:**  
  `return response()->json(array(
                'error' => true,
                'content' => "Failed",
                'status_code' => 404
            ));`