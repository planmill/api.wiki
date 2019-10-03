# WebHooks

Planmill service could notify external servers when some change occured in data. This is done with webhooks. 

For example, when some account is updated, planmill will send POST request to specified url, with payload about changed object.

![](https://github.com/planmill/api/blob/master/docs/webhook-service.png)

## Start using webhooks

1. Create new role for API access
1. Create new user and assign that role
1. Add access to Power user (or new role that you created) to use hooks.
HRM -> Users -> View user api key (Employeedirectory.Users view api key)
    If above access right is not added, you will get "401 Unauthorized"
1. Create api registration key for that user (https://online.planmill.com/YOURINSTANCE/api/registrations.jsp)
1. Setup service that will listen for requests
    * E.g. http://YOUR_SERVER/accountupdate
1. Create hook with HTTP request
    * POST https://online.planmill.com/YOURINSTANCE/api/1.5/hook
    * {"hook":"account.update", "url":"http://YOUR_SERVER/accountupdate"}
1. Change name of some account, and observe trigger in your service
    * POST {"hook":"account.update","eventUser":1,"Id":123}



## Technical details

Code example of creating webhook: 

### List of currently supported webhooks

See API docs for currently supported webhooks:
https://developers.planmill.com/api/#hooks

### Example of hook creation

POST https://online.planmill.com/YOURINSTANCE/api/1.5/hook
{"hook":"account.update", "url":"http://YOUR_SERVER/accountupdate"}

Code example: https://github.com/planmill/api-data-helper/blob/master/src/test/java/com/planmill/api/datahelper/test/WebHooks.java

### Example of POST message to provided URL

{"hook":"account.update","eventUser":50,"Id":1104}

Code example of listening for hook: https://github.com/planmill/api-data-helper/blob/master/src/main/java/com/planmill/api/datahelper/webhooks/WebHookListener.java

If your service return non 2xx HTTP status or service is not reachable, error will be logged for further investigation. Planmill don't provide access for these logs. 

<table>
<thead>
<tr>
<th>Resource</th>
<th>add</th>
<th>update</th>
<th>delete</th>
<th>readyforacceptance</th>
<th>extra details</th>
</tr>
</thead>
<tbody>
<tr>
<td>Project</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>No</td>
<td></td>
</tr>
<tr>
<td>Request</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>No</td>
<td>eventUser and eventProject supported</td>
</tr>
<tr>
<td>Account</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>No</td>
<td></td>
</tr>
<tr>
<td>Timecard (dayreport)</td>
<td>Yes</td>
<td>Yes</td>
<td>No</td>
<td>No</td>
<td>UI updates are not getting hooks updates only API updates can be supported by hooks</td>
</tr>
<tr>
<td>TimeSheet (timereport)</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>No</td>
<td></td>
</tr>
<tr>
<td>Absence</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>eventUser and eventProject supported</td>
</tr>
<tr>
<td>Task</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>No</td>
<td></td>
</tr>
<tr>
<td>Team</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>No</td>
<td></td>
</tr>
<tr>
<td>User</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>No</td>
<td></td>
</tr>
<tr>
<td>Assignment</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>No</td>
<td></td>
</tr>
</tbody>
</table>		


<h5>Limitations : </h5>

- By default only 10 hook triggers can be fired on one action at the max 
- payload exclusion list is possible for specific fields
- payload can be excluded fully from hooks by custom configuration