This document is to present a simplified process in which data are processed.


#### Basic information

_The application consists of two pages:_
* [Public website](https://bfm.makingwaves.com/) - presents general statistics
* [Internal website](https://bfm.makingwaves.com/dashboard) - allows to register new users, manual activities management and shows charts presenting various statistics

The following diagram shows a simplified process:
![website_diagram](https://github.com/makingwaves/BurnForMoney/blob/master/docs/website_diagram.png)

#### User registration

A new user can be added using his Strava account. All you have to do is enter a special page that will redirect you to the [page](https://bfm.makingwaves.com/strava) used to grant BFM permissions to read data from Strava.

![request_to_authorization](https://github.com/makingwaves/BurnForMoney/blob/master/docs/request_to_authorization.png)

After receiving the authorization code, the process of adding the user to the application starts. It involves the registration of the user, confirmation by email and downloading all of his activities from the beginning of the month.

![authorization_code_to_command](https://github.com/makingwaves/BurnForMoney/blob/master/docs/authorization_code_to_command.png)

When this process is completed, the BFM application will receive information about new user activities using the [Webhooks Events API](https://developers.strava.com/docs/webhooks/)

![stravaapi_to_funcapp](https://github.com/makingwaves/BurnForMoney/blob/master/docs/stravaapi_to_funcapp.png)


#### Projections

All data in the application are stored in the document database in the form of events (Event Sourcing), subsequent events are processed into a form of projection, which simplify their reading and allow for the construction of more complex queries

![command_to_projection](https://github.com/makingwaves/BurnForMoney/blob/master/docs/command_to_projection.png)
