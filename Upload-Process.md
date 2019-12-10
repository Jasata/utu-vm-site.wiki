# Basic flow

* Teacher / staff member **(authentication still unresolved!)** is in a possession of a virtual machine export or USB OS image.
* vm.utu.fi/upload.html page features an upload functionality, wherein the a fore mentioned person submits the image.
* Upload mechanism is client-controlled server-passive partitioned process using HTML5 File Api.
* Server makes a fast-space-allocation (one null byte write and file close) by using connection initialization parameters from the browser, to ensure that disk space will not accidentally run out during the transfer. (Note: Will not work with Reiser FS).
* Once client is satisfied that the image is transferred completely and without errors, it uses the transfer signature to initiate server-side image analysis by handing it over to next REST API endpoint (GET).
* This RES API endpoint responds with JSON that either contains verbose reasons why the uploaded image cannot be accepted (in which case the client parses it into a readable/printable report) OR, it responds with a JSON form containing all the attributes extracted from the image as well as the attributes that the user should/could fill in (in which case the client generates and form to match).
* Form is POST'ed to the same API endpoint, and responded to with either a success (ending the client side process) or with an error and the JSON form with received values, and field specific errors (in which case the client repeats the form step).
* On success, the server updates the database record and relocates the image to "accepted and processed" storage.

NOTE: When tied into some kind of identity, interrupted processes can be resumed - even uploads under certain conditions. For this reason, server will hold interrupted content for [configurable = 7] number of days before deleting them as dead weight.

## Client-side library (Flow.js)

Version under development is based on [Flow.js](https://github.com/flowjs/flow.js/) which, while lacking proper documentation, is mature and stable. This library can take care of the file transfer, but is entirely unsuited for the next steps, which will have to be specifically created for this project (initial search for a suitable dynamic REST API based form generators was deeply unsatisfactory).

## Server-size processor

There are no Python implementations for this technology. I will have to create one from scratch (takes 4 to 6 days, depending on issues that are not entirely predictable).
