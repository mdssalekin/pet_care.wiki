# Use Case details

### Title: Browse Foster Homes
 **Actor:** Pet Owners, Foster Homes, Admins <br/> 

**Scenario:**
1. Pet Owners can view the available foster homes page.
1. Foster homes can view the available foster homes page.
1. Admins can view the available foster homes page.

**Exception:**
1. If there isn't any available foster homes, pet owner will be asked to browse emergency foster homes.

**Precondition:**
1. Pet owners, Foster Homes and Admins can read and write English.
2. Pet owners, Foster Homes and Admins have devices that support internet service.
3. Pet owners, Foster Homes and Admins have internet connection.
4. Pet owners, Foster Homes and Admins are familiar with web browsing and can interact with website.

**Postcondition:**
1. Successful: Pet owners will get desired foster home for their pets.
1. Unsuccessful: Pet Owners will redirected to emergency contact lists.
1. Exception: Pet owners will get a request to go to emergency foster home lists.


### Title: Set Meetings
 **Actor:** Pet Owners, Foster Homes, Admins <br/> 

**Scenario:**
1. Pet Owners will be able to set meeting to foster homes and admins.
1. Foster homes will be able to set meeting to pet owners and admins.
1. Admins will be able to set meeting to foster homes and pet owners.

**Precondition:**
1. Pet owners, Foster Homes and Admins can read and write English.
2. Pet owners, Foster Homes and Admins have devices that can make calls.
2. Pet owners, Foster Homes and Admins have devices that support internet service.
3. Pet owners, Foster Homes and Admins have internet connection.
4. Pet owners, Foster Homes and Admins are familiar with web browsing and can interact with website.

**Postcondition:**
1. Successful: Pet owners, Foster Homes or Admins get connected by chat or phone calls.
1. Unsuccessful: Due to network error or internet connectivity, Pet owners, Foster Homes or Admins will fail to contact each other.
1. Exception: Set another meeting date or time.


### Title: Update My Profile
 **Actor:** Pet Owners, Foster Homes, Admins <br/> 

**Scenario:**
1. Pet Owners can update their profile.
1. Foster homes can update their profile.
1. Admins can update their profile.

**Precondition:**
1. Pet owners, Foster Homes and Admins can read and write English.
2. Pet owners, Foster Homes and Admins have devices that support internet service.
3. Pet owners, Foster Homes and Admins have internet connection.
4. Pet owners, Foster Homes and Admins are familiar with web browsing and can interact with website.

**Postcondition:**
1. Successful: Pet owners, Foster Homes or Admins will be updated with their current information.
1. Unsuccessful: Pet owners, Foster Homes or Admins will misunderstood each other.
1. Exception: Notify Pet owners, Foster Homes or Admins to update profile if any complain occurs.


### Title: Emergency Foster Home Request
 **Actor:** Pet Owners, Foster Homes, Admins <br/> 

**Scenario:**
1. Pet Owners can view the emergency homes.
1. Foster homes can view the emergency request from pet owners.
1. Admins can view the emergency homes and request simultaneously.

**Exception:**
1. If there isn't any available emergency homes, pet owners will be asked to contact admins.

**Precondition:**
1. Foster homes have a device with internet connectivity.
1. Pet owners have a device with internet connectivity.
1. Admins have a device with internet connectivity.

**Postcondition:**
1. Successful: Doctors, Users, Hospital login to the site.
1. Unsuccessful: Due to network error or internet connectivity, users, doctors, hospitals are unable to log in.
1. Exception: Redirect the unregistered users to the register page.

### Title: Authentication
 **Actor:** Pet Owner, Foster Home, Admin <br/> 

**Scenario:**
1. Pet Owner can view the login page.
1. Foster home can view the login page.
1. Admin can view the login page.

**Exception:**
1. Handling unregistered users & redirecting them to register page.

**Precondition:**
1. Pet owners have a device with internet connectivity.
1. Foster home have a device with internet connectivity.
1. Admin have a device with internet connectivity.
1. Pet owner are registered.
1. Foster home are registered.
1. Admin are registered.

**Postcondition:**
1. Successful: Pet owners, Foster home, Admin login to the site.
1. Unsuccessful: Due to network error or internet connectivity pet owners, admins, foster homes are unable to log in.
1. Exception: Redirect the unregistered users to the register page.