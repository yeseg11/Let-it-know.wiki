# User Manual Page

### About the App

"Let It Know" is a web application that offers the LGBT community a monthly / weekly / daily calendar that includes all the LGBT community events in Jerusalem offered by "the Open House for Pride and Tolerance in Jerusalem" and other organizations in Jerusalem. The app will also provide recommendations for activities / restaurants etc.

You download the application and see all the relevant events in Jerusalem according your convenience, without missing any event because all the events sync with the facebook pages of the organizations.

### Install & compile

"Let It Know" is a web application so there is no need to install or compile anything. 

### Minimum requirement

"Let It Know" is hosted on an online server, to run "Let It Know" on our local machine the user is required to use a 
web browser that is capable of running Javascript code and display HTML content (e.g [Chrome](https://www.google.com/chrome/), [Opera](http://www.opera.com/) , [Safari](https://support.apple.com/downloads/safari), [Firefox](https://www.mozilla.org/en-US/firefox/new/?f=111)).


### Updates

There is no requirement by our userbase to handle any update, the updates will be handled by the hosting server, the updated code should simply replace the old one in the hosting directory.

### How to work with the app?

No need to sign up,the app is public and everyone can Take an interest in offered events

after loading the page, all the events will be stored in the user's local memory and a small table under the calendar will 
show up with a checkbox matching for every event source. every checked checkbox will unfilter the events from the specified host. 

the admin page located at the top left will include a login form, after successfully log in the user can request the admin a new facebook page to add to it's database, an admin that logs in can approve said page, admins can also manage users on a different page and move their permissions to a different user.

the user management page that the admin can access to can assign a color per-user basis and delete or change password for existing users.

### Project directories
* /docs -> project documentation
* /pic -> pictures of diagrams.
* /src -> source code, divided by version starting from 1.
* /release -> released source code of a finished project upon completion.

### Licenses

the project is licensed under the MIT license, meaning that the permission to obtain the code of this software and it's documenatations and the restriction to copy/modify/merge/publish/distribute,sublicense, and/or sell
copies of the Software is non existant, every of the aformentioned actions is possible and free-of-charge. 

### Technical Support and bugs

For technical support please contact the [team](https://github.com/yeseg11/Let-it-know/wiki/Team).

If you encounter a bug during your use of our application, please submit an issue request on our project's [issue](https://github.com/yeseg11/Let-it-know/issues) page.


# Online software integration specification and minimal software requirements 
* Coming out app is based on [FullCalendar JS by Adam Shaw](https://fullcalendar.io/), therefore it's subjected to all of FullCalendar's minimal requirements, being MomentJS 2.4, JQuery JS 1.5 and FullCalendar software >= v2, Coming out functions as a mobilized version of the FullCalendar JS by basing it's work on [Jordan Reiter's FullCalendar mobile API](https://github.com/JordanReiter/fullcalendar-mobile) therefore it's credited to a minimal system requirements of FullCalendar v1.5.2.

 to run Coming out on a mobile machine, device has to support JQuery 1.7, JQuery UI 1.5.1, Moment JS 2.4 and FullCalendar 1.5.2.

 to run Coming out on a desktop or laptop machine, device has to support JQuery 1.5, JQuery UI 1.5, Moment JS 2.4 and FullCalendar Software v2 and above. both desktop and mobile version of Coming out has been fully tested under the envoirment of Google Chrome, which is propsed as the ideal envoirment to run the application. 

* Coming out has full integration and support for Facebook page (and event) management, Google Calendar data management and Google Firebase database, as of such, Coming out is subjected to [Google API's](https://console.developers.google.com/) minimal requirements and [Facebook Graph API](https://developers.facebook.com/) minimal requirements, since both are very dynamic we cannot list them here. 
* Coming out's database consists of the following data: * Usernames and password (visible and editable by admin only) : It's mainly there when the admin wants to access the user's private data which cannot be accessed from outside in our native envoirment 
* Usernames and corresponding nicknames (Visible by everyone, editable by users and above only): let's the interepter have a different meaning of user's name instead of email or username, such as company name. 
* Facebook page database (Visible by everyone, editable by users and above only): Let's the interepter know which Facebook pages is available for view on Coming out.
* Google Calendar ID database (visible by everyone, editable by users and above only): Let's the interepter know which Google Calendar id is availaboe for view on Coming out 
* Usernames and corresponding colors (Visible by everyone, editable by admin only): Let's the interepter know which user matches with which color when displaying data 
* Manual event database (Visible by everyone, editable by users): Let's the interepter know all the events available on Coming out manually without any server sync (except Google Firebase database) 
* Auto approve (Visible by everoyne, editable by admin): Let's the admin configuration page know who should be automaticilly approved to disturbute a page without the admin's physical approval. 
* Admin (Visible and editable by admin): Tells the interepter who is the boss ;). 
## Load timing 
* Facebook 
  * Each Facebook API request from a page can load a maximum of 25 events per 'sub page' divided inside Facebook Graph API. 
  * each stack of 25 events response by Facebook Graph API takes at the most 402 ms with mobile rated connection as of 2017. 
  * as of now, Coming out loads ALL the event catalog offered by the page, in the future, if possible, we plan to load only pages within 2 months radius. 
  * the amount of events required for more than 5 seconds load is 13, meaning that Coming out is oriented to about 12 different Facebook pages that can cover an entire month of events in order to load more than 5 seconds (which is considered slow on todays terms) on mobile rated internet connection as of 2017. 
  * Google Firebase & Google Calendar 
  * an entire database that bottlenecks the Facebook Graph API, covers the entire month in manual events and holds more than one event per Google Calendar ID with 10 users takes between 210 ms and 255 ms on mobile rated Internet connection as of 2017 
  * that means that Google database servers and Google Calendar servers will not increase loading time more than Facebook Graph API as long as it's use is rational and sophisticated, but admin should proceed in caution. 
  * Google Firebase database may be very responsive but it's traffic is subjected to use, therefore development and implentation of Coming out should consider [Google Firebase membership and it's payment plan](https://firebase.google.com/pricing/) 
 * any and all user-database operation such as log-in,register,delete user and change password is subjected to use of Firebase Auth, therefore requires the use of SSL (https), and provides Google Auth rated security log-in. ## Configuration. 
* Facebook 
  * to use Facebook Graph API, one must provide Facebook Graph API key, use your own API key on ../config.js to rewrite the predefined value of facebook_api variable. 
  * Facebook's CORS protection requires you to configure your website on Facebook Graph API webpage, if unauthorized access is detected by Facebook servers, user won't be able to sync events with Facebook e.g:![loading](https://i.stack.imgur.com/dFQkb.png "Facebook Graph API example") 
  * upon successfull configuration, Coming out should be able to sync with Facebook upon database retrievel 
* Google Firebase 
  * in order to provide security, an application needs to have it's own Google Firebase app space. 
  * the app space configuration script (which is provided by Google Firebase web service) must be overwritten on ../config.js file e.g: ![loading](https://cdn-images-1.medium.com/max/800/1*Qp4CoHNEO0jTkv0J1Ilh4Q.jpeg "Google Firebase configuration") 
  * user must set custom rules for use on Google Firebase to integrate with Coming out e.g: ![loading](https://intensifystudio.com/help/wp-content/uploads/sites/4/2017/03/firebase-database-rules.png "Rules") 
## rules file: 
```javascript 
{
  "rules": {
    ".read": true,
    ".write": "auth != null",
     "admin": {
      ".read": true,
   	  ".write": "auth.token.email == root.child('admin').val()+'@gmail.com'"
    },
  	"Users": {
       "$user_id": 
       	{
      ".read": true,
   	  ".write": "auth.token.email == root.child('admin').val()+'@gmail.com' || auth.token.email==$user_id+'@gmail.com'"
       }
    }  ,
      "Crds": {
      ".read": "auth.token.email == root.child('admin').val()+'@gmail.com'",
   	  ".write": "auth.token.email == root.child('admin').val()+'@gmail.com'"
       
    },
   "notification": {
      ".read": true,
   	  ".write": "auth.token.email == root.child('admin').val()+'@gmail.com'"
       
    }
    
  }
}
``` 
  * upon the configuration of the server, user should create an admin account by using Firebase Auth service on [Firebase server](https://firebase.google.com) e.g: ![loading](https://www.tutorialspoint.com/firebase/images/firebase_email_authentication_user.jpg "create user") click "ADD USER" to open the interface 
  * configure anonymus email program 
  * you MUST use the suffix of @gmail.com on this case, however only the prefix will be used as username. 
  * after completing the user configuration process, user should register as admin by creating an admin "node" on firebase database e.g: ![loading](https://3.bp.blogspot.com/-UlwFxWhwI28/V9BK8FRjGUI/AAAAAAAAGMI/aVauTwYuJ0U9zaX2P37PcprCzbCYyh7-QCLcB/s1600/Firebase%2B%252B%2BConsole.png "Create node") press the green "+" icon, on the "key" field input "admin" (without quotes), on the value input the email chosen for the username without the @gmail.com suffix. upon completion, your software is fully integrated with Coming out, you can test your app and access by using your account creditinals on the app log-in page.


