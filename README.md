hello-mule

A small MuleSoft app that receives a job-failure ticket and decides where it should go.

It's the integration part of my ops-automation project: the Python analyzer finds failed jobs, and this app receives the tickets.

What it does
Listens for a ticket on http://localhost:8081/hello
Routes it with a Choice router:
AccessDenied goes down the "send to ticket system" path
anything else goes down the "send to retry" path
Transforms the ticket with DataWeave and replies in JSON
Example

Send this:

json
{"job": "CUSTOMER_FEED_S3", "reason": "AccessDenied"}

Get back this:

json
{"received": "CUSTOMER_FEED_S3", "reason": "AccessDenied", "status": "Needs a human"}
How to run it
Open the project in VS Code with the Anypoint Extension Pack installed.
Press F5 and wait for the app to start.
Send a ticket from Python:
python
import requests

ticket = {"job": "CUSTOMER_FEED_S3", "reason": "AccessDenied"}
response = requests.post("http://localhost:8081/hello", json=ticket)
print(response.json())
What's next

The two paths only write a log line for now. Next, each path will send the ticket somewhere real.
