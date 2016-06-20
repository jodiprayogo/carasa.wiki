### 1. Source Codes ###
The controller for the admin management features are located in here: 

https://github.com/jodiprayogo/carasa/blob/master/app/Http/Controllers/PageController.php


### 2. Registering an Admin ###

Click the plus ('+') button in the admin management page.

**Landing Page**
![](https://github.com/jodiprayogo/carasa/blob/master/public/img/wiki/Screenshot_2016-05-25_20-56-12ijwd.png)

The functions that are responsible for the admin registration can be found in the URL above and they are : 

**a. createAdmin**

This function returns that the returns the landing page to the browser.

![](https://github.com/jodiprayogo/carasa/blob/master/public/img/wiki/Screenshot_2016-05-25_20-00-05.png)

**b. registerAdmin**

This function connects the registration to the database and saves the registration parameters by calling adminSaver

![](https://github.com/jodiprayogo/carasa/blob/master/public/img/wiki/Screenshot_2016-05-25_20-48-28.png)

**adminSaver**

This function is used to save form parameters for admin registration and editing.

![](https://github.com/jodiprayogo/carasa/blob/master/public/img/wiki/Screenshot_2016-05-25_20-48-43.png)

**What To Do**

Just put your name, preferred username, email and preferred password in the form. There will be form validations. The form validations available are empty input checking, username checking, and email checking. You have to fill all form inputs. If you put an already existing email or username, a warning will be given to youon the landing page.

### 3. Editing An Admin ###

Note : the url has /username suffix, and the username is the admin username that has been defined in the database so don't go changing it randomly or else it might return an error.

**Landing Page**

![](https://github.com/jodiprayogo/carasa/blob/master/public/img/wiki/Screenshot_2016-05-25_21-05-44.png)

The responsible functions are : 

**a.editAdmin**

Returns the landing page to the browser

![](https://github.com/jodiprayogo/carasa/blob/master/public/img/wiki/Screenshot_2016-05-25_21-05-44.png)

**b.saveAdmin**

Save the edited admin parameters

![](https://github.com/jodiprayogo/carasa/blob/master/public/img/wiki/Screenshot_2016-05-25_21-11-17.png)

**What To Do**

Just put your name, existing or new username, email and existing or new password in the form. There will be form validations. The form validations available are empty input checking, username checking, and email checking. You have to fill all form inputs. If you put an already existing email or username, a warning will be given to you on the landing page.

### 4. Deleting an Admin ###

The only function responsible for this is the delete admin

**deleteAdmin**

![](https://github.com/jodiprayogo/carasa/blob/master/public/img/wiki/Screenshot_2016-05-25_21-24-24.png)

**What To Do**
Just click delete on one of the admins in the admin management page and you're done. Warning : No yes/no question will be given for this process.






