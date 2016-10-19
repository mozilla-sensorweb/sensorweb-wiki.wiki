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

There's a [specification](http://opengeospatial.github.io/ets-sta10/) for a suite of conformance tests. And a [reference implementation](https://github.com/opengeospatial/ets-sta10) of it. This implementation needs to be run with OGC's [TEAM Engine] tool. It would be great to have them running in our CI environment before starting the work in our own SensorThings API implementation.

<strong>Estimation: 1 week.</strong>

### SensorThings API implementation.

This task needs a deeper analysis of the API specification that I didn't do yet, so I can't really tell about the smaller tasks.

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

### MQTT Extension
In addition to support HTTP protocol, a SensorThings service may support MQTT protocol to enhance the SensorThings service publish and subscribe capabilities.

<strong>Estimation: 4 weeks.</strong>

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

## Service cost estimate

### Tool
[Tool to calculate bandwith and storage requirements](https://ferjm.github.io/cloud-cost-estimator/).

### Requests per second (RPS)
#### Sensor stations requests
We will know exactly the number of active sensor stations that we have at any given time. And we will know as well the desired refresh rate for sensors observations. With these two values and assuming that we can spread the number of sensor stations requests along the ideal refresh rate as suggested [bellow](https://github.com/mozilla-sensorweb/sensorweb-wiki/wiki/SensorWeb-cloud#strategies-to-reduce-the-number-of-requests-per-second), we will get an almost constant number of requests per second, that can be calculated just by dividing the number of sensors between its desired refresh rate.

Sensor stations will be using the SensorThings API to push their observations to the cloud. Looking at SensorUp's playground requests

```ssh
POST /st-playground/proxy/v1.0/Datastreams(275878)/Observations HTTP/1.1
Host: pg-api.sensorup.com
Accept: application/json, text/javascript, */*; q=0.01
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate, br
Referer: https://pg.sensorup.com/datastream.html?datastreamId=275878
Content-Type: application/json
St-P-Session-Token: XXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXX
Content-Length: 59
Cache-Control: no-cache

{"phenomenonTime":"2016-10-11T14:04:28.685Z","result":"25"}
```

The above request has a header of 0.556KB and a body of 0.333KB. Apart from the PM2.5 sensor air quality readings we want to get humidity and temperature. So let's say that each observation request takes ~1KB. These requests generates a response of size ~2.62KB (0.333KB for the body and 2.29KB for the headers) that we can round to ~3KB. 

Taking different refresh rates for sensor observations and cloud data and using the [estimator tool](https://ferjm.github.io/cloud-cost-estimator/) we get these numbers:

| Observations frequency | Cloud refresh frequency  | RPS  | Data transferred in | Data transferred out |
|:----------------------:| :-----------------------:|:----:|:-------------------:|:--------------------:|
| 1 minute               | 5 minutes                | 33.3 | ~210.11GB/month     | ~353.4 GB/month      |
| 1 minute               | 1 hour                   | 2.77 | ~168.5 GB/month     | ~180.6 GB/month      |
| 1 minute               | 24 hours                 | 0.11 | ~164.9 GB/month     | ~165.4 GB/month      |
| 3 minutes              | 5 minutes                | 33.3 | ~100.2 GB/month     | ~243.6 GB/month      |
| 3 minutes              | 1 hour                   | 2.77 | ~58.7 GB/month      | ~70.7 GB/month       |
| 3 minutes              | 24 hours                 | 0.11 | ~55.1 GB/month      | ~55.6 GB/month       |
| 5 minutes              | 5 minutes                | 33.3 | ~78.2 GB/month      | ~221.6 GB/month      |
| 5 minutes              | 1 hour                   | 2.77 | ~36.7 GB/month      | ~48.7 GB/month       |
| 5 minutes              | 24 hours                 | 0.11 | ~33.1 GB/month      | ~33.6 GB/month       |

These numbers are only for sensor stations pushing their observations. They don't include sensor management related requests, although this kind of requests should not increase the numbers significantly.

#### User requests
Estimating the number of user requests per second is harder. We don't know how many users will access SW or how frequent their usage will be. We don't know either how much traffic every user generates cause we haven't built our client apps yet. We can just make some assumptions based on the desired number of daily active users (DAU) after 3 months in production: 10K DAU. And take the [first pilot's](http://sensorweb.io/index.html) web client as a starting point for these estimations.

Let's assume as well that these DAU use our web client 3 times a day. That give us a total of 30K accesses per day. For each load the current pilot generates ~95 requests, that we can round to 100. These requests generate a total traffic of ~2.8MB. This means that we can expect:

* Requests Per Second: **~35 RPS**.
* Data transferred: **~0.08 MB/second** == **~210GB/month**.

These numbers are big because they assume a worst case scenario where all the requests come from a web client and no caching technique is applied. In this scenario every request involves transferring the whole set of assets. Note that we can expect that the numbers will be significantly reduced just by the usage of the browser cache and 
can be reduced even more if we implement [offline support](https://github.com/mozilla-sensorweb/sensorweb-wiki/wiki/SensorWeb-cloud/_edit#web-app) via Service Workers and Cache as suggested bellow.

Just by relying on the browser HTTP cache, we can reduce the [data transferred](https://tools.pingdom.com/#!/c35WTx/https://sensorweb.io/sensor.html?id=H1Xu-mxB) in almost half of the previous size: ~1.6MB. That means a total traffic of **~120GB/month**.

### Storage cost per sensor station
Taking [Gost](https://github.com/Geodan/gost) data model as a base, we need ~17Mb just to host a PostgresSQL/PostGIS database with the SensorThings API schema. Registering a single sensor station (including creating a [Datastream](http://docs.opengeospatial.org/is/15-078r6/15-078r6.html#28), [Location](http://docs.opengeospatial.org/is/15-078r6/15-078r6.html#26), etc. for it) takes ~3.6Kb. So to store 10K sensor stations we need at least ~57Mb (17Mb + 36Mb) of storage. This number is small enough that we can ignore it for now. What really makes the storage size increase are the observations coming from the sensor stations.

For each observation coming from a sensor station we need ~0.24 Kb more. Running the [estimator tool](https://ferjm.github.io/cloud-cost-estimator/) with six different values for observations and cloud refresh rates we get these numbers:

| Observations frequency | Cloud refresh frequency  | Storage per sensor | Total storage        |
|:----------------------:| :-----------------------:|:------------------:|:--------------------:|
| 1 minute               | 5 minutes                |~10.1 MB/month      | ~98.9 GB/month       |
| 1 minute               | 1 hour                   |~10.1 MB/month      | ~98.9 GB/month       |
| 1 minute               | 24 hours                 |~10.1 MB/month      | ~98.9 GB/month       |
| 3 minutes              | 5 minutes                |~3.4 MB/month       | ~32.9 GB/month       |
| 3 minutes              | 1 hour                   |~3.4 MB/month       | ~32.9 GB/month       |
| 3 minutes              | 24 hours                 |~3.4 MB/month       | ~32.9 GB/month       |
| 5 minutes              | 5 minutes                |~2.0 MB/month       | ~19.7 GB/month       |
| 5 minutes              | 1 hour                   |~2.0 MB/month       | ~19.7 GB/month       |
| 5 minutes              | 24 hours                 |~2.0 MB/month       | ~19.7 GB/month       |

### AWS cost simulations

| Observations frequency | Cloud refresh frequency  | Estimated cost     | AWS simulation       |
|:----------------------:| :-----------------------:|:------------------:|:--------------------:|
| 1 minute               | 5 minutes                |~1171 $/month       | [simulation](https://calculator.s3.amazonaws.com/index.html#key=calc-3BA27E80-8D56-43B8-8BC4-69CF6F5AE964&r=IAD)       |
| 1 minute               | 1 hour                   |~1154 $/month       | [simulation](https://calculator.s3.amazonaws.com/index.html#key=calc-363CA5C4-D04E-4626-8C97-9957EC94489B&r=IAD)       |
| 1 minute               | 24 hours                 |~1152 $/month       | [simulation](https://calculator.s3.amazonaws.com/index.html#key=calc-A64D1A15-319F-430A-9F17-C8DE31B7641B&r=IAD)       |
| 3 minutes              | 5 minutes                |~815 $/month        | [simulation](https://calculator.s3.amazonaws.com/index.html#key=calc-17E159DA-00B0-47A8-BAB1-D780B24AD89F&r=IAD)       |
| 3 minutes              | 1 hour                   |~797 $/month        | [simulation](https://calculator.s3.amazonaws.com/index.html#key=calc-DC2D576B-90FA-46FB-81D0-66A684159303&r=IAD)       |
| 3 minutes              | 24 hours                 |~796 $/month        | [simulation](https://calculator.s3.amazonaws.com/index.html#key=calc-88062D94-B49F-42EE-96B7-3E2B9249FF1C&r=IAD)       |
| 5 minutes              | 5 minutes                |~743 $/month        | [simulation](https://calculator.s3.amazonaws.com/index.html#key=calc-B2E3E304-961B-47E7-8C53-B4778C26FA3A&r=IAD)       |
| 5 minutes              | 1 hour                   |~726 $/month        | [simulation](https://calculator.s3.amazonaws.com/index.html#key=calc-8179FCCD-D393-48D3-9EDA-53AFCFA5F380&r=IAD)       |
| 5 minutes              | 24 hours                 |~725 $/month        | [simulation](https://calculator.s3.amazonaws.com/index.html#key=calc-4E970BF7-899D-4FB3-8588-812B66AE9ABA&r=IAD)       |

These simulations assume storage requirements for a year. Running the service for a longer time without a data purge strategy will increase monthly costs.

## Strategies to reduce the number of requests per second
Given that we control part of the clients that will be making requests to our cloud services, we can implement some strategies to reduce the number of these requests.

### Sensor stations
* Sensor stations may implement different strategies to limit the number of requests to the SW services. For example, a sensor station may choose to batch observations during night time or if no change is found with respect to a previous observation.

* The cloud service may also implement a protocol to balance the load by spreading the number of requests coming from sensor stations in time. Because we know the number of active sensor stations at any given time and we know the ideal refresh rate, we can create and provide different time windows for different sensor stations to make their requests. This way we will avoid traffic spikes caused by sensor stations or the worst case scenario where all the sensor stations push their observation data at a exact time. For example, let's say that we expect to have 1K active sensor stations. And we want to get observations every 20 seconds. We will be creating 1k different windows of 20 milliseconds each for sensor observations. Each sensor station will need to ask to the cloud service for one of these time windows to push its observations. With these numbers, if we follow this protocol, we will be constantly receiving ~50 sensor stations observations every second. Note that for low refresh rates (< 2 or 3 seconds) and/or low number of active sensors it may not make sense to implement something like this.

* While sensor stations may batch requests or have a very high refresh rate, we still want to provide close to real time data. To achieve that, the cloud service could request a sensor station to send its latest queued observations by sending a push notification (via [MQTT](http://mqtt.org/)?).

### Web app.
* The SW web app can implement offline support (via [Service Workers](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API) and [Cache](https://developer.mozilla.org/en-US/docs/Web/API/Cache) APIs) to reduce the number of requests required to the cloud service.