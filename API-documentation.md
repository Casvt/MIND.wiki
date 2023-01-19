Here under, you'll find documentation for every api endpoint.

Some notes:
1. The api token automatically expires after 1 hour
2. If json data needs to be send over in the body, the header `Content-Type: application/json` must be set
3. The api key needs to be given in every request after logging in, by using the url variable `api_key`, like this: `/api/{ENDPOINT}?api_key={API_KEY}`

# Authentication

## /api/auth/login
### POST
```
Description: Login to a user account
Requires being logged in: No
Parameters (body):
	username (required): the username of the user account
	password (required): the password of the user account
Returns:
	200:
		The apikey to use for further requests and expiration time (epoch)
	400:
		KeyNotFound: One of the required parameters was not given
	401:
		PasswordInvalid: The password given is not correct for the user account
	404:
		UsernameNotFound: The username was not found
```

## /api/auth/logout
### POST
```
Description: Logout of a user account
Requires being logged in: Yes
Returns:
	200:
		Logout successful
```

## /api/auth/status
### GET
```
Description: Get current status of login
Requires being logged in: Yes
Returns:
	200:
		The username of the logged in account and the expiration time of the api key (epoch)
```

# User management

## /api/user/add
### POST
```
Description: Create a new user account
Requires being logged in: No
Parameters (body):
	username (required): the username of the new user account
	password (required): the password of the new user account
Returns:
	201:
		The user id of the new user account
	400:
		KeyNotFound: One of the required parameters was not given
		UsernameInvalid: The username given is not allowed
		UsernameTaken: The username given is already in use
```

## /api/user
### PUT
```
Description: Change the password of the user account
Requires being logged in: Yes
Parameters (body):
	new_password (required): the new password of the user account
Returns:
	200:
		Password updated successfully
	400:
		KeyNotFound: One of the required parameters was not given
```

### DELETE
```
Description: Delete the user account
Requires being logged in: Yes
Returns:
	200:
		Account deleted successfully
```

# Notification Services
## /api/notificationservices
### GET
```
Description: Get a list of all notification services
Requires being logged in: Yes
Returns:
	200:
		The id, title and url of every notification service
```

### POST
```
Description: Add a notification service
Requires being logged in: Yes
Parameters (body):
	title (required): the title of the notification service
	url (required): the apprise url of the notification service
Returns:
	200:
		The id of the new notification service
	400:
		KeyNotFound: One of the required parameters was not given
```

## /api/notificationservices/{id}
### GET
```
Description: Get a specific notification service
Requires being logged in: Yes
URL Parameters:
	{id}:
		The id of the notification service
Returns:
	200:
		All info about the notification service
	404:
		No notification service found with the given id
```

### PUT
```
Description: Edit the notification service
Requires being logged in: Yes
URL Parameters:
	{id}:
		The id of the notification service
Parameters (body):
	title: The new title of the entry.
	url: The new apprise url of the entry.
Returns:
	200:
		Notification service updated successfully
	400:
		The apprise url is invalid
	404:
		No notification service found with the given id
```

### DELETE
```
Description: Delete the notification service
Requires being logged in: Yes
URL Parameters:
	{id}:
		The id of the notification service
Returns:
	200:
		Notification service deleted successfully
	404:
		No notification service found with the given id
```

# Library management
## /api/reminders
### GET
```
Description: Get a list of all reminders
Requires being logged in: Yes
Parameters (url):
	sort_by: how to sort the result. Allowed values are 'title', 'title_reversed', 'time' and 'time_reversed'
Returns:
	200:
		The id, title, text, time, notification_service, notification_service_title, repeat_quantity and repeat_interval of each reminder
```

### POST
```
Description: Add a reminder
Requires being logged in: Yes
Parameters (body):
	title (required): the title of the reminder
	time (required): the epoch timestamp that the reminder should be sent at
	notification_service (required): the id of the notification service to use to send the notification
	text: the body of the reminder
	repeat_quantity ('year', 'month', 'week', 'day', 'hours', 'minutes'): The quantity of the repeat_interval
	repeat_interval: The number of the interval
Returns:
	200:
		The info about the new reminder entry
	400:
		KeyNotFound: One of the required parameters was not given
```

## /api/reminders/search
### GET
```
Description: Search through the list of reminders
Requires being logged in: Yes
Parameters (url):
	query (required): The search term
Returns:
	200:
		The search results, listed like GET /reminders
	400:
		KeyNotFound: One of the required parameters was not given
```

## /api/reminders/{id}
### GET
```
Description: Manage a specific reminder
Requires being logged in: Yes
URL Parameters:
	{id}:
		The id of the reminder
Returns:
	200:
		All info about the reminder
	404:
		No reminder found with the given id
```

### PUT
```
Description: Edit the reminder
Requires being logged in: Yes
URL Parameters:
	{id}:
		The id of the reminder
Parameters (body):
	title: The new title of the entry.
	time: The new epoch timestamp the the reminder should be send.
	notification_service: The new id of the notification service to use to send the reminder.
	text: The new body of the reminder.
	repeat_quantity ('year', 'month', 'week', 'day', 'hours', 'minutes'): The quantity of the repeat_interval
	repeat_interval: The number of the interval 
Returns:
	200:
		Reminder updated successfully
	404:
		No reminder found with the given id
```

### DELETE
```
Description: Delete the reminder
Requires being logged in: Yes
URL Parameters:
	{id}:
		The id of the reminder
Returns:
	200:
		Reminder deleted successfully
	404:
		No reminder found with the given id
```

# Template management
## /api/templates
### GET
```
Description: Get a list of all templates
Requires being logged in: Yes
Returns:
	200:
		The id, title, notification_service and text of every template
```

### POST
```
Description: Add a template
Requires being logged in: Yes
Parameters (body):
	title (required): the title of the template
	notification_service (required): the id of the notification service to use to send the notification
	text: the body of the template
Returns:
	200:
		The info about the new template entry
	400:
		KeyNotFound: One of the required parameters was not given
```

## /api/templates/{id}
### GET
```
Description: Manage a specific template
Requires being logged in: Yes
URL Parameters:
	{id}:
		The id of the template
Returns:
	200:
		All info about the template
	404:
		No template found with the given id
```

### PUT
```
Description: Edit the template
Requires being logged in: Yes
URL Parameters:
	{id}:
		The id of the template
Parameters (body):
	title: The new title of the entry.
	notification_service: The new id of the notification service to use to send the reminder.
	text: The new body of the template.
Returns:
	200:
		Template updated successfully
	404:
		No template found with the given id
```

### DELETE
```
Description: Delete the template
Requires being logged in: Yes
URL Parameters:
	{id}:
		The id of the template
Returns:
	200:
		Template deleted successfully
	404:
		No template found with the given id
```