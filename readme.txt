Environment setup (Pouch route: sidecar + backend + UI)
1) Prerequisites

Node.js (for backend + sidecar)

Your Desktop UI runnable package (exe/jar)

Make sure ports do not conflict (backend often 3000, sidecar per config)

2) Start CouchDB (required for Pouch route)
docker run -d --name couchdb \
  -p 5984:5984 \
  -e COUCHDB_USER=admin \
  -e COUCHDB_PASSWORD=secret \
  couchdb:3


Check: http://127.0.0.1:5984/ returns CouchDB welcome JSON.

3) Start sidecar (mars-pouch-sidecar-exp2patch)
npm install
npm run start


Ensure sidecar config points to CouchDB, DB name, and its listening port.

4) Start backend (mars-lite-backend-exp-instrumented-exp2patch-…)
npm install
npm run start


Ensure backend is configured to forward Pouch engine requests to the sidecar (e.g., POUCH_SIDECAR_URL=...).

Check: http://127.0.0.1:3000/health

5) Launch Desktop UI

Set:

Engine = pouch

Scenario = your target scenario

NetProfile = start with P0

RunId = fixed for recording

6) Pre-recording sanity checks

UI submission works (no errors)

Backend status endpoint returns data for the runId

CouchDB shows document writes/updates