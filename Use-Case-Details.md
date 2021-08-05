# Use Case Details

## Title:Registration/Sign up

**Actor:** Doctor, User.

**Scenario:**
* Doctor can view the sign up page.
* Doctor has to put his/her name, date of birth, NID number/Birth Certificate number, contact number, email id, house address, specialist in, chamber 01 and its location, chamber 2 and its location, available time for each chamber and password.
* Users can view the sign up page.
* Users have to put their name, date of birth, NID number/Birth Certificate number, contact number, email id and house address, password.

**Exception:**
* Identifying the same name user and show a message to have a unique username.

**Precondition:**
* Doctors have a device with internet connectivity.
* Users have a device with internet connectivity.
* Users can read and write English.
* Users are familiar with web browsing and can interact with websites.
* Doctors must have a NID or birth certificate.
* Users must have a NID or birth certificate.

**Postcondition:**
* Successful: Doctors, Users sign up to the site.
* Unsuccessful: Due to network error or internet connectivity or absence of a NID or birth certificate users, doctors are unable to register.
* Exception: same name users will see a message to choose a unique name for signing up.

## Title:Registration/Sign up

**Actor:** Doctor, User.

**Scenario:**
* Doctor can view the sign up page.
* Doctor has to put his/her name, date of birth, NID number/Birth Certificate number, contact number, email id, house address, specialist in, chamber 01 and it’s location, chamber 2 and it’s location, available time for each chamber and password.
* Users can view the sign up page.
* Users have to put their name, date of birth, NID number/Birth Certificate number, contact number, email id and house address, password.

**Exception:**
* Identifying the same name user and show a message to have a unique username.

**Precondition:**
* Doctors have a device with internet connectivity.
* Users have a device with internet connectivity.
* Users can read and write English.
* Users are familiar with web browsing and can interact with websites.
* Doctors must have a NID or birth certificate.
* Users must have a NID or birth certificate.

**Postcondition:**
* Successful: Doctors, Users log in to the site.
* Unsuccessful: Due to network error or internet connectivity or wrong username or password users, doctors are unable to log in.
* Exception: Unregistered users should be sent to the registration page.

## Title: Choose an area

**Actor:** User.

**Scenario:**
* Users can choose the area according to his/ her hospital location preference. 
* Users can choose the area according to his/ her doctor’s chamber location.
 
**Exception:**
* Users writing the wrong location name while choosing an area will not see their desired location.

**Precondition:**
* Users have a device with internet connectivity.
* Users can read and write English.
* Users are familiar with web browsing and can interact with websites.
* Users clearly know hospital location or doctor’s chamber location.

**Postcondition:**
* Successful: Users choose their desired location.
* Unsuccessful: Due to network error or internet connectivity or lack of location knowledge users may be unable to choose location.
* Users writing the wrong location name while choosing an area will not see their desired location.



## Title: Provide prescription

**Actor:** Doctor

**Scenario:**
   * Doctors can consult with patient in his chamber.
   *    Doctors can provide prescription to patient which is send through message.

**Exception:**
  *  Handling frequent data requests can slow down server.

**Precondition:**
   	* Doctors have a device with internet connectivity.
*    	Doctors are registered.
*     	Doctors are logged in.
*         Doctor have the patient’s information.


## Title: Online payment

**Actor: User, Doctor

**Scenario:**

   1. User can see doctor’s payable accounts.
   2. User can pay doctor’s visit through any third party like bkash, nagad etc.

**Exception:**

   1. Handling frequent data requests can slow down server.
   2. User input error. 

**Precondition:**

   1. Doctors have a device with internet connectivity.
   2. Doctors must have payable account.
   3. User must have payable account.
   4. User need to know about doctor’s visit or fee. 

**Postcondition:**

   1. Successful: User can pay doctor`s fee and doctor received that. 
   2. Unsuccessful: Due to network error or internet connectivity, user is unable to pay.
   3. Exception: Stay in the same page if possible.

