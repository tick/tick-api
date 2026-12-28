Tick API
====================

This is version 2 of the Tick API.  This API has been designed around RESTful concepts with JSON for serialization.

URL
---
Use HTTPS. Subscription URLs start with `https://www.tickspot.com/{subscription_id}/api/v2/`. For example, the URL for client 12 in subscription 1 is `https://www.tickspot.com/1/api/v2/clients/12.json`. If we change the API in backward-incompatible ways, we'll bump the version marker and maintain stable support for the old URLs.


Authentication
--------------

Each request needs a subscription ID and an API token. To find yours, log in to Tick, click **Account**, then **Edit Profile**, and look under **API Information**. If you belong to more than one subscription, switch to each one to get its ID and token.

If other people will use your app, have each person paste in their own subscription ID and token. Never ask for their Tick password.

Send the token in the `Authorization` header, in this format:

```shell
Authorization: Token token=ApV99yzvwApV99yzvwApV99yzvwApV99yzvw
```

See [Roles](sections/roles.md) for how tokens work across subscriptions.

User Agent
----------
Include your application name and contact email in the `User-Agent` header. Replace the example address with one where we can reach you.

```shell
User-Agent: MyCoolApp (developer@example.org)
```

Browser requests
----------------

Browsers set their own `User-Agent`. Send your application name and contact email in `X-Tick-User-Agent`. This example uses the current user's API token and subscription ID.

```javascript
const response = await fetch(
  `https://www.tickspot.com/${subscriptionId}/api/v2/projects.json`,
  {
    headers: {
      Authorization: `Token token=${token}`,
      "X-Tick-User-Agent": "MyCoolApp (developer@example.org)"
    }
  }
)
```

Body Format
----------
All data is serialized with JSON and UTF-8 encoded.  This means that you have to send `Content-Type: application/json; charset=utf-8` when you're POSTing or PUTing data into Tick. All API URLs end in .json to indicate that they accept and return JSON.

You'll receive a `415 Unsupported Media Type` response code if you attempt to use a different URL suffix or leave out the `Content-Type` header.

Sample GET
-------
To make a request for all the projects on your subscription, you'd append the projects index path to the base url to form something like https://www.tickspot.com/999999999/api/v2/projects.json. In cURL, that looks like:

```shell
curl -H "Authorization: Token token=ApV99yzvwApV99yzvwApV99yzvwApV99yzvw" \
     -H 'User-Agent: MyCoolApp (developer@example.org)' \
  https://www.tickspot.com/999999999/api/v2/projects.json
```
Sample POST
------------
To create a project, use an administrator's token. Supply the client ID and the user ID of an owner from the same subscription.

```shell
curl -H "Authorization: Token token=ApV99yzvwApV99yzvwApV99yzvwApV99yzvw" \
     -H 'Content-Type: application/json' \
     -H 'User-Agent: MyCoolApp (developer@example.org)' \
     -d '{ "project": { "name": "My new project!", "client_id": 999, "owner_id": 4 } }' \
  https://www.tickspot.com/999999999/api/v2/projects.json
```

Pagination
----------

Most collection APIs paginate their results. The first request returns up to 100 records. Check the next page for more results by adding the `page` parameter to your request.  For example, `page=2`, then `page=3`, and so on until you get an empty response.

The [user lists](sections/users.md) return all visible users in a single request and ignore the `page` parameter.

Use HTTP caching
----------------

You must make use of the HTTP freshness headers to lessen the load on our servers (and increase the speed of your application!). Most requests we return will include an `ETag` or `Last-Modified` header. When you first request a resource, store this value, and then submit them back to us on subsequent requests as `If-None-Match` and `If-Modified-Since`. If the resource hasn't changed, you'll see a `304 Not Modified` response, which saves you the time and bandwidth of sending something you already have.


Rate limits
-----------

Authenticated requests have a limit of **600 requests per minute per user**. The allowance is shared across subscriptions, API tokens, endpoints, and API versions, including legacy v1 requests and the v2 roles endpoint.

All API requests also count toward a limit of **6,000 requests per minute per IP address**. This includes failed authentication and requests to endpoints that do not require authentication. Applications and users that share an IP address share this allowance.

Each 60-second window starts with the first counted request. Requests that return `304 Not Modified` still count toward the limits.

When either limit is exceeded, Tick returns `429 Too Many Requests` before running the requested action. The response includes `Retry-After: 60`. Wait at least the number of seconds in `Retry-After` before retrying. Browser clients can read this header through CORS.

Spread large imports and syncs over time. Changing endpoints, subscriptions, or API versions does not give the same user a separate allowance.


Handling errors
---------------

If Tick is having trouble, you might see a 5xx error. `500` means that the app is entirely down, but you might also see `502 Bad Gateway`, `503 Service Unavailable`, or `504 Gateway Timeout`. It's your responsibility in all of these cases to retry your request later.


API reference
-------------

[Clients](sections/clients.md) · [Projects](sections/projects.md) · [Tasks](sections/tasks.md) · [Entries](sections/entries.md) · [Timers](sections/timers.md) · [Users](sections/users.md) · [Roles](sections/roles.md)

Thanks!
----------------------

Thank you for checking out Tick's API and please don't hesitate to reach out and let us know how you are using the API to help people track their time and hit their budgets.  Feel free to use GitHub issues to post any issues or feature requests.

Please tell us how we can make the API better. If you have a specific feature request or if you found a bug, please use GitHub issues. Fork these docs and send a pull request with improvements.

To talk with us and other developers about the API, [post a question on StackOverflow](http://stackoverflow.com/questions/ask) tagged `tick` or [check out our support section](http://www.tickspot.com/help).
