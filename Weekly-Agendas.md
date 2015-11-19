## Agenda for 10/23 - 11/6 ##

- Create a mock-up diagram of the project application workflow (sketch machines involved, what's running on the machines, communcation between machines, et cetera).
- Set up [OpenLorenz](OpenLorenz) on each team member's local machine.
- Set up [Conduit](Conduit) on each team member's local machine.
- Determine which section(s) of the project each individual team member will work on.

## Agenda for 11/6 - 11/27 ##

- Determine which section(s) of the project each individual team member will work on.
- **Security Agenda**
  - Secure the AWS instance on which the application code will be running (e.g. using SSH keys, IP tables).
  - Set up basic authentication in OpenLorenz for application communication (e.g. using plain text passwords).
  - Set up SSL communication between the application and OpenLorenz (see [the Apache SSL documentation](https://httpd.apache.org/docs/2.2/ssl/) and [CertStrap](https://github.com/square/certstrap)).
- **Application Agenda**
  - Modify OpenLorenz so that it can accept communication from a remote application (e.g. Conduit).
    - Create an OpenLorenz endpoint to accept communication from a remote service on a hard coded port.
    - Save the incoming application data to an internal OpenLorenz directory for later use.
  - Modify the OpenLorenz front end so that it can locate and request saved application data (work with front end developers).
- **Front End Agenda**
  - Create an example OpenLorenz portlet that displays a simple hard coded message.
  - Modify the OpenLorenz front end so that it can locate and request saved application data (work with application developers).
  - Modify the example portlet to display the incoming application data.

## Agenda for 11/27 - 12/11 ##

- Coming Soon!