# Goal
This is a Prebid-server side portion of modifications required to support Prebid Server Event Notifications proposal.

# Proposed changes

## /event endpoint
A new GET /event endpoint will be created to allow Web browsers and mobile applications to notify about different ad events (win, imp, etc). 

### Query parameters
| Query Parameter | Required? | Description |
|---|---|---| 
| t | yes | Type of the event. Allowed values: win, imp |
| b | yes | Bid ID, expected to be unique at least within single bidder |
| f | no | Format of the tracking pixel image to return. Allowed values: i (image), b (blank) |

### Response
Possible response codes:

| Code | Description |
|---|---|
| 200 | Event notification has been accepted and delivered for processing |
| 400 | Request is invalid: missing required query parameters, incorrect value etc. |

If “f=i” query parameter is present in the request URL, the response body will contain a blank tracking pixel and “Content-Type” header will specify corresponding image format (“image/png” or “image/jpeg”). Else if “f=b”, the response body will be empty and the "Content-Length: 0" header.

### Description
Handler of this endpoint will simply create an event object and pass it to the corresponding Analytics interface.
Event object should contain following fields coming from the request to this endpoint:

| Field name | Description |
|---|---|
| t (type) | Enum indicating the Type of event. Possible values: win - the ad server accepted this bidID as the winner; imp - the ad (video or banner) has rendered |
| b (bidid) | String value of bid ID |

## New Bid Extension fields
During handling of /openrtb2/{auction,amp} requests after successfully completing the auction the application will add following extensions to each bid:

| Extension | Value |
|---|---|
| response.seatbid.bid.ext.prebid.events.win | ${EXTERNAL_URL}/event?t=win&b=${BID_ID} |
| response.seatbid.bid.ext.prebid.events.imp | ${EXTERNAL_URL}/event?t=imp&b=${BID_ID} |

Additionally a new targeting parameter will be added (this is primarily for AMP and app requests but will not hurt having it in response to other requests either):

| Targeting parameter | Value |
|---|---|
| hb_winurl | ${EXTERNAL_URL}/event?t=win&b=BIDID |
| hb_bidid_BIDDER | ${BID_ID} |

Substitution variables explanation:
* ${EXTERNAL_URL} - specified in application configuration external URL of the Prebid Server (for example prebid-server.rubiconproject.com)
* ${BID_ID} - from seatbid.bid.bidid
BIDID - this is a macro that will be resolved by the Prebid Universal Creative

These modifications will be done only if account specified in request (in either request.app.publisher.id or request.site.publisher.id) has event notifications enabled in the application configuration. To facilitate this a new configuration property will be introduced:

## Configuration property
### Description

We're adding a config value called 'events.accounts-enabled', which is a list of accounts supporting event notifications.

We're also adding a new field to the Accounts DB query: events_enabled, which is a more convenient way of defining the accounts for which to process events.
