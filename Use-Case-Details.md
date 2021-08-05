# Use Case Details


##  Title: Provide prescription
Actor: Doctor

Scenario:
   1. Doctors can consult with patient in his chamber.
   2. Doctors can provide prescription to patient which is send through message.

Exception:
   1. Handling frequent data requests can slow down server.

Precondition:
   1.	Doctors have a device with internet connectivity.
   2.	Doctors are registered.
   3.	Doctors are logged in.
   4.	Doctor have the patient’s information.


## Title: Online payment
Actor: User, Doctor

Scenario:

   1. User can see doctor’s payable accounts.
   2. User can pay doctor’s visit through any third party like bkash, nagad etc.

Exception:

   1. Handling frequent data requests can slow down server.
   2. User input error. 

Precondition:

   1. Doctors have a device with internet connectivity.
   2. Doctors must have payable account.
   3. User must have payable account.
   4. User need to know about doctor’s visit or fee. 

Postcondition:

   1. Successful: User can pay doctor`s fee and doctor received that. 
   2. Unsuccessful: Due to network error or internet connectivity, user is unable to pay.
   3. Exception: Stay in the same page if possible.

