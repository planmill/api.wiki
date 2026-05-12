# WebHooks

## Flow Diagram of Planmill Webhooks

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
    * POST https://online.planmill.com/YOURINSTANCE/api/1.5/hooks
    * {"hook":"request.update", "url":"http://YOUR_SERVER/accountupdate",  "eventUser":545, "eventProject" : 66}
       <p> eventUser and eventProject is optional. "request.update" and "timereport.update" supported for these optional parameters.</p>
1. Change name of some account, and observe trigger in your service
    * POST {"hook":"request.update","url":"http://YOUR_SERVER/accountupdate","Id":123}

## Technical details

### List of currently supported webhooks

See [API docs](https://developers.planmill.com/api/#hooks) for currently supported webhooks.

[JSON Schema of a triggered hook](https://tiny-marshmallow-f2dd6c.netlify.app/api_docs/triggered_hook.schema).

The payload data format follows the structure of “get single” calls of the respective endpoints, but all fields use string data types. Currently, the JSON Schema for a triggered hook covers absence, account, project, opportunity, task, and time report payloads, but does not yet include assignment, request, team or user payloads. Delete hooks do not always support payload, in case you need payload for some delete hooks currently not covered, contact PlanMill customer service. 

### Example of hook creation

POST https://online.planmill.com/YOURINSTANCE/api/1.5/hooks
{"hook":"account.update", "url":"[http://YOUR_SERVER/accountupdate]"}

You may create url addresses to catch webhooks for testing purposes by following the guide [here](https://pipedream.com/docs/workflows/quickstart).

[Code example](https://github.com/planmill/api-data-helper/blob/master/src/test/java/com/planmill/api/datahelper/test/WebHooks.java). 

### Example of POST message to provided URL (Check the access from System.Hooks.Definitions.account before performing this action ,for example)

{"hook":"account.update","eventUser":50,"Id":1104}

Code example of listening for hook: https://github.com/planmill/api-data-helper/blob/master/src/main/java/com/planmill/api/datahelper/webhooks/WebHookListener.java

If your service return non 2xx HTTP status or service is not reachable, error will be logged for further investigation. Planmill don't provide access for these logs. 

<table>
<thead><tr><th>Event</th><th>Item Type</th><th>Description</th></tr></thead>
<tbody>
<tr><td>project.add</td><td>Project</td><td>Subscribe to new project creation</td></tr>
<tr><td>project.update</td><td>Project</td><td>Subscribe to project updates</td></tr>
<tr><td>project.delete</td><td>Project</td><td>Subscribe to project delete</td></tr>
<tr><td>request.add</td><td>Request</td><td>Subscribe to new request creation</td></tr>
<tr><td>request.update</td><td>Request</td><td>Subscribe to request updates. eventUser and eventProject supported</td></tr>
<tr><td>request.delete</td><td>Request</td><td>Subscribe to request delete</td></tr>
<tr><td>account.add</td><td>Account</td><td>Subscribe to new account creation</td></tr>
<tr><td>account.update</td><td>Account</td><td>Subscribe to account updates</td></tr>
<tr><td>account.delete</td><td>Account</td><td>Subscribe to account delete</td></tr>
<tr><td>absence.add</td><td>Absence</td><td>Subscribe to absence add</td></tr>
<tr><td>absence.update</td><td>Absence</td><td>Subscribe to absence update</td></tr>
<tr><td>absence.delete</td><td>Absence</td><td>Subscribe to absence delete</td></tr>
<tr><td>absence.readyforacceptance</td><td>Absence</td><td>Subscribe to absence readyforacceptance</td></tr>
<tr><td>timereport.add</td><td>Timereport</td><td>Subscribe to timereport creation</td></tr>
<tr><td>timereport.readyforacceptance</td><td>Timereport</td><td>Subscribe to timereport readyforacceptance</td></tr>
<tr><td>timereport.update</td><td>Timereport</td><td>Subscribe to timereport updates. eventUser and eventProject supported</td></tr>
<tr><td>timereport.delete</td><td>Timereport</td><td>Subscribe to timereport delete</td></tr>
<tr><td>task.add</td><td>Task</td><td>Subscribe to new task creation</td></tr>
<tr><td>task.update</td><td>Task</td><td>Subscribe to task updates</td></tr>
<tr><td>task.delete</td><td>Task</td><td>Subscribe to task delete</td></tr>
<tr><td>team.add</td><td>Team</td><td>Subscribe to new team creation</td></tr>
<tr><td>team.update</td><td>Team</td><td>Subscribe to team updates</td></tr>
<tr><td>team.delete</td><td>Team</td><td>Subscribe to team delete</td></tr>
<tr><td>user.add</td><td>User</td><td>Subscribe to new user creation</td></tr>
<tr><td>user.update</td><td>User</td><td>Subscribe to user updates</td></tr>
<tr><td>user.delete</td><td>User</td><td>Subscribe to user delete</td></tr>
<tr><td>assignment.add</td><td>Assignment</td><td>Subscribe to new assignment creation</td></tr>
<tr><td>assignment.update</td><td>Assignment</td><td>Subscribe to assignment updates</td></tr>
<tr><td>assignment.delete</td><td>Assignment</td><td>Subscribe to assignment delete</td></tr>
</tbody>
</table>		
		

<h5>Limitations : </h5>

- By default only 10 hook triggers can be fired on one action at the max 
- payload exclusion list is possible for specific fields
- payload can be excluded fully from hooks by custom configuration
- Only "https" endpoints can be registered as triggering url.
- Here eventUser, eventProject supported only for request.update and timereport.update