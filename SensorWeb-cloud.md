# SensorWeb cloud

* [Architecture](https://github.com/mozilla-sensorweb/sensorweb-server/blob/master/doc/architecture.md)
* [Security](https://github.com/mozilla-sensorweb/sensorweb-server/blob/master/doc/security.md)

## Tasks breakdown and effort estimation.

### SensorWeb API
Some of the tasks I can think of for this are:
* Design and documentation of the API. So far we have only designed and documented
the [API for clients](https://github.com/mozilla-sensorweb/sensorweb-server/blob/master/doc/API.md#api-endpoints). We have the SensorThings API as a good base for our own
public API, but we still need to define an API for all the other stuff surrounding
it. This involves some deep reading and understanding of the user stories and the
SensorThings API.
* API endpoints implementation. Just implementing the barebones of the API.
No handling logic.
* SensorUp API wrapper implementation. Make our public API handling logic use
SensorUp's API sandbox.

<strong>Estimation: 3 weeks.</strong>

### SensorThings API test suite implementation.

There's a specification for a suite of conformance tests. It would be great to have
them in place before starting the work in our own SensorThings API implementation.
And it makes sense to have them after building the SensorUp sandbox wrapper, so we
can test our own tests.

<strong>Estimation: 1 week.</strong>

### SensorThings API implementation.

This task needs a deeper analysis of the API specification that I didn't do yet,
so I can't really tell about the smaller tasks.

<strong>Estimation: 12 weeks</strong>

### Users Manager.

Even if we don't use an external IdP for the MVP, we need to implement the concept
of SensorWeb user. Without IdP these will be anonymous users. For each user we will be
storing things like push endpoints, session tokens, the list of watched sensors, etc.

<strong>Estimation: 2 weeks without IdP. +3 weeks for IdP integration.</strong>

### Notifications manager.

This requires dealing with two external APIs (Apple's and Googles's one) and
implementing the logic to handle and using the different push endpoints per user.

<strong>Estimation: 3 weeks.</strong>

### Sensors heartbeat monitor.

<strong>Estimation: 2 weeks.</strong>

### Security.

This one is hard to estimate and even if it listed after all the other
tasks, its priority should also be high. This should be a continuous effort,
just like testing. Just to give a number, I would say that we can spend 5 weeks
polishing all the security related stuff (TLS, client credentials, tokens, scopes,
security reviews, etc.).

<strong>Estimation: 5 weeks.</strong>

### Admin console.

This one depends on how much functionality we want to add here. Since this is an
internal tool and there are no user stories specifically related to this, we have more
flexibility here. IMHO at the very least we need a way to generate and revoke API credentials
(the basics of this is already done), manage users (if we finally have IdP) and
sensors. Basic authentication is also done, but we need to move to something more solid
(likely FxA OAuth, with session management).

<strong>Estimation: 6 weeks.</strong>

### Others

There are some other basic things that we need to do for any cloud service.
* Backoff protocol
* Load tests
* Proper logging
* Cache
* Telemetry
* Load balance strategy. We will be periodically receiving requests from sensor stations every X seconds. We should implement a load balance strategy to spread sensor requests in different temporal windows.

### Unknowns

This still concerns me. If we want to have data privacy, I think we need something
like what I suggest [here](https://github.com/mozilla-sensorweb/sensorweb-server/blob/master/doc/security.md#5-privacy-issues-storing-user-locations). We will need to check with rfkelly how much effort would
be required to implement something like that or if he can think of an alternative and
simpler approach.
