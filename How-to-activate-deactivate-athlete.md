#### How to activate athlete

Any player who has previously been deactivated can be reactivated in the system. Reactivation will allow to collect information about new activities from the moment of activation.

````
POST https://bfmfunc-strava-prod.azurewebsites.net/api/support/athlete/{athleteId:guid}/activate?code=secret
{athleteId}: id of the athlete who should be activated
{code}: authorization code
````

#### How to deactivate athlete

The athlete may be deactivated (for example after leaving the job). This will stop collecting data about new activities, but it does not permanently remove historical data. In addition, the athlete can [deauthorize](https://support.strava.com/hc/en-us/articles/216918807-Changing-Personal-Settings) the application to acquire data which results in the same effect.

````
POST https://bfmfunc-strava-prod.azurewebsites.net/api/support/athlete/{athleteId:guid}/deactivate?code=secret
{athleteId}: id of the athlete who should be deactivated
{code}: authorization code
````