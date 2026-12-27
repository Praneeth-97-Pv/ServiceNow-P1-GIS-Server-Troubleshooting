# ServiceNow GIS Server Performance Troubleshooting

## Contents
- [GIS server performance issue](#1-gis-server-performance-issue-and-operational-impact)
- [P1 incident response](#2-p1-incident-management-and-response-process)
- [GIS diagnostics](#3-gis-service-diagnostics-and-evidence-collection)
- [Baseline integration code](#4-existing-gis-integration-code-before-optimization)
- [Optimized integration code](#5-optimized-gis-integration-code-after-optimization)
- [Performance validation](#6-solution-execution-and-performance-validation)
- [Execution results and technical findings](#7-execution-results-and-technical-findings)
- [ServiceNow incident management](#8-servicenow-incident-management-and-resolution-workflow)
- [Root cause analysis](#9-root-cause-analysis-and-preventive-measures)

## 1. GIS Server Performance Issue and Operational Impact

A geographic information system (GIS) provides map layers and asset information to business users. In this representative incident, a GIS asset viewer becomes slow when it retrieves details for multiple assets. Repeated feature-service requests may cause delays and timeouts, preventing operational teams from obtaining location-related information. Confirm affected users, service criticality, business impact, urgency, and available workarounds before activating major incident management.

## 2. P1 Incident Management and Response Process

| Stage | Primary action |
| --- | --- |
| Detect and assess | Identify the affected GIS service and layer; assess business impact and user scope. |
| Coordinate | Open an incident in ServiceNow, engage the incident commander and technical owners. |
| Investigate | Use ServiceNow outbound REST requests, response codes, script output and transaction evidence. |
| Restore and verify | Prepare an approved fix, compare identical data and verify GIS service functionality. |
| Resolve and review | Record restoration, link a problem record and complete the post-incident review (PIR). |

### Troubleshooting and Execution

All diagnostic and comparison scripts in this document use server-side JavaScript and `sn_ws.RESTMessageV2` in Scripts - Background. Incident tracking and review use ServiceNow forms, work notes, and logs. No separate programming runtime or terminal is needed. The GIS feature service remains an external ArcGIS endpoint reached by ServiceNow.

## 3. GIS Service Diagnostics and Evidence Collection

In ServiceNow, open All → System Definition → Scripts - Background, select the appropriate scope (Global for the PDI example), and run the diagnostic script below. It requests metadata from the same public layer used for the performance test.

```javascript
(function () {
    var endpoint =
        'https://services.arcgis.com/8df8p0NlLFEShl0r' +
        '/arcgis/rest/services/NaturalDisasters_Earthquakes' +
        '/FeatureServer/0?f=json';
    try {
        var start = new Date().getTime();
        var req = new sn_ws.RESTMessageV2();
        req.setEndpoint(endpoint);
        req.setHttpMethod('GET');
        req.setHttpTimeout(15000);
        var res = req.execute();
        var status = res.getStatusCode();
        gs.info('HTTP Status: ' + status);
        gs.info('Elapsed ms: ' + (new Date().getTime()-start));
        if (status != 200) throw new Error('HTTP ' + status);
        var data = JSON.parse(res.getBody());
        if (data.error || !data.objectIdField) {
            throw new Error('Invalid feature-layer response');
        }
        gs.info('GIS layer available: ' + data.name);
        gs.info('Object ID field: ' + data.objectIdField);
    } catch (e) {
        gs.error('GIS check failed: ' + e.message);
    }
})();
```

**Observed output — GIS feature-layer diagnostics**

![Observed output — GIS feature-layer diagnostics](screenshots/01-gis-service-diagnostics.png)

For a private GIS site, confirm the approved hostname, context path, network route, authentication and MID Server if required. A designated ArcGIS server health-check URL is `/arcgis/rest/info/healthcheck?f=json`. The public layer check above tests feature-layer availability, not overall site health.

### Where to investigate within ServiceNow
- Review Background Script output, System Logs and available outbound web-service logs. Correlate HTTP status, duration, endpoint and messages.
- If a service-not-found response occurs, verify the exact service and layer reference. For a timeout, check connectivity and escalate GIS/server investigation to the owning team.

## 4. Existing GIS Integration Code Before Optimization

Run the complete standalone baseline script below in **Scripts - Background**. It uses the working public GIS query endpoint and the three known sample object IDs.

```javascript
(function () {

    var URL = 'https://services.arcgis.com/8df8p0NlLFEShl0r' +
        '/arcgis/rest/services/NaturalDisasters_Earthquakes' +
        '/FeatureServer/0/query';

    var apiCalls = 0;

    function fetch(ids) {

        var req = new sn_ws.RESTMessageV2();

        req.setEndpoint(URL);
        req.setHttpMethod('GET');
        req.setHttpTimeout(15000);

        req.setQueryParameter('f', 'json');
        req.setQueryParameter('objectIds', ids.join(','));
        req.setQueryParameter('outFields', '*');
        req.setQueryParameter('returnGeometry', 'false');

        apiCalls++;

        var res = req.execute();
        var status = res.getStatusCode();

        if (status != 200) {
            throw new Error('HTTP ' + status);
        }

        var data = JSON.parse(res.getBody());

        if (data.error) {
            throw new Error(data.error.message);
        }

        if (data.exceededTransferLimit || !data.features) {
            throw new Error('Incomplete GIS response');
        }

        return data.features;
    }

    function before(ids) {

        var rows = [];

        for (var i = 0; i < ids.length; i++) {

            gs.info('Fetching Object ID: ' + ids[i]);

            var features = fetch([ids[i]]);

            rows.push(features.length ?
                features[0].attributes : null);
        }

        return rows;
    }

    try {

        var ids = [1, 2, 3];

        var start = new Date().getTime();

        var results = before(ids);

        var elapsed = new Date().getTime() - start;

        var records = 0;

        for (var i = 0; i < results.length; i++) {
            if (results[i] !== null) {
                records++;
            }
        }

        gs.info('----- BEFORE OPTIMIZATION -----');
        gs.info('Total REST API Calls: ' + apiCalls);
        gs.info('Total Records: ' + records);
        gs.info('Execution Time: ' + elapsed + ' ms');
        gs.info('Results: ' + JSON.stringify(results));

    } catch (e) {

        gs.error('GIS Query Failed: ' + e.message);

    }

})();
```

**Observed output — standalone baseline test**

![Observed output — standalone baseline test](screenshots/02-before-optimization.png)

### Existing Code Execution Flow and Performance Bottlenecks

The before function calls the feature-service query once for each selected object ID. Three IDs require three requests; repeated IDs repeat the request. This pattern introduces network and processing overhead. The common helper validates HTTP status, GIS errors and incomplete results.

## 5. Optimized GIS Integration Code After Optimization

Run the standalone optimized script below in **Scripts - Background**. The function removes duplicate IDs, fetches bounded batches and restores input order.

```javascript
(function () {

    var URL = 'https://services.arcgis.com/8df8p0NlLFEShl0r' +
        '/arcgis/rest/services/NaturalDisasters_Earthquakes' +
        '/FeatureServer/0/query';

    var OID = 'OBJECTID_1';
    var MAX_BATCH = 100;
    var apiCalls = 0;

    function fetch(ids) {

        var req = new sn_ws.RESTMessageV2();

        req.setEndpoint(URL);
        req.setHttpMethod('GET');
        req.setHttpTimeout(15000);

        req.setQueryParameter('f', 'json');
        req.setQueryParameter('objectIds', ids.join(','));
        req.setQueryParameter('outFields', '*');
        req.setQueryParameter('returnGeometry', 'false');

        apiCalls++;

        var res = req.execute();
        var status = res.getStatusCode();

        if (status != 200) {
            throw new Error('HTTP ' + status);
        }

        var data = JSON.parse(res.getBody());

        if (data.error) {
            throw new Error(data.error.message);
        }

        if (data.exceededTransferLimit || !data.features) {
            throw new Error('Incomplete GIS response');
        }

        return data.features;
    }

    function after(ids) {

        var unique = [], seen = {}, found = {}, rows = [];
        var i, j, key, batch, features, attrs;

        for (i = 0; i < ids.length; i++) {

            key = String(ids[i]);

            if (!seen[key]) {
                seen[key] = true;
                unique.push(ids[i]);
            }
        }

        for (i = 0; i < unique.length; i += MAX_BATCH) {

            batch = unique.slice(i, i + MAX_BATCH);

            gs.info('Fetching Batch: ' + batch.join(','));

            features = fetch(batch);

            for (j = 0; j < features.length; j++) {

                attrs = features[j].attributes;
                found[String(attrs[OID])] = attrs;
            }
        }

        for (i = 0; i < ids.length; i++) {

            rows.push(found[String(ids[i])] || null);
        }

        return rows;
    }

    try {

        var ids = [1, 2, 3];

        var start = new Date().getTime();

        var results = after(ids);

        var elapsed = new Date().getTime() - start;

        var records = 0;

        for (var i = 0; i < results.length; i++) {

            if (results[i] !== null) {
                records++;
            }
        }

        gs.info('----- AFTER OPTIMIZATION -----');
        gs.info('Total REST API Calls: ' + apiCalls);
        gs.info('Total Records: ' + records);
        gs.info('Execution Time: ' + elapsed + ' ms');
        gs.info('Results: ' + JSON.stringify(results));

    } catch (e) {

        gs.error('GIS Query Failed: ' + e.message);
    }

})();
```

**Observed output — standalone optimized test**

![Observed output — standalone optimized test](screenshots/03-after-optimization.png)

### Code Optimization and Performance Enhancements

| Before | After |
| --- | --- |
| One outbound query per requested ID. | One query per batch of up to 100 unique IDs. |
| Repeated inputs trigger repeated lookups. | Duplicate IDs are fetched once. |
| Record order follows the original request. | The result is mapped back to the same input order. |
| Missing records return null. | Missing records remain null and fail validation. |

Normalize sorts attribute keys for comparison. Both versions request attributes only. Preserve required geometry, filters, and access controls for map rendering.

## 6. Solution Execution and Performance Validation

Run the complete standalone comparison script below in **Scripts - Background** using the known sample IDs 1, 2 and 3. It performs three individual requests and one batched request, compares the returned attributes, and reports elapsed time. Do not concatenate the previous two complete scripts with this one.

```javascript
(function () {

    var URL = 'https://services.arcgis.com/8df8p0NlLFEShl0r' +
        '/arcgis/rest/services/NaturalDisasters_Earthquakes' +
        '/FeatureServer/0/query';

    var OID = 'OBJECTID_1';
    var MAX_BATCH = 100;
    var apiCalls = 0;

    // Common GIS REST API function
    function fetch(ids) {

        var req = new sn_ws.RESTMessageV2();

        req.setEndpoint(URL);
        req.setHttpMethod('GET');
        req.setHttpTimeout(15000);

        req.setQueryParameter('f', 'json');
        req.setQueryParameter('objectIds', ids.join(','));
        req.setQueryParameter('outFields', '*');
        req.setQueryParameter('returnGeometry', 'false');

        apiCalls++;

        var res = req.execute();
        var status = res.getStatusCode();

        if (status != 200) {
            throw new Error('HTTP ' + status);
        }

        var data = JSON.parse(res.getBody());

        if (data.error) {
            throw new Error(data.error.message);
        }

        if (data.exceededTransferLimit || !data.features) {
            throw new Error('Incomplete GIS response');
        }

        return data.features;
    }

    // Before optimization
    function before(ids) {

        var rows = [];

        for (var i = 0; i < ids.length; i++) {

            gs.info('Fetching Object ID: ' + ids[i]);

            var features = fetch([ids[i]]);

            rows.push(features.length ?
                features[0].attributes : null);
        }

        return rows;
    }

    // After optimization
    function after(ids) {

        var unique = [];
        var seen = {};
        var found = {};
        var rows = [];

        var i, j, key, batch, features, attrs;

        for (i = 0; i < ids.length; i++) {

            key = String(ids[i]);

            if (!seen[key]) {
                seen[key] = true;
                unique.push(ids[i]);
            }
        }

        for (i = 0; i < unique.length; i += MAX_BATCH) {

            batch = unique.slice(i, i + MAX_BATCH);

            gs.info('Fetching Batch: ' + batch.join(','));

            features = fetch(batch);

            for (j = 0; j < features.length; j++) {

                attrs = features[j].attributes;
                found[String(attrs[OID])] = attrs;
            }
        }

        for (i = 0; i < ids.length; i++) {

            rows.push(found[String(ids[i])] || null);
        }

        return rows;
    }

    // Normalize attributes for accurate comparison
    function normalize(rows) {

        return rows.map(function (row) {

            if (row === null) {
                return null;
            }

            var ordered = {};

            Object.keys(row).sort().forEach(function (key) {
                ordered[key] = row[key];
            });

            return ordered;
        });
    }

    // Compare before and after performance
    function compare(ids) {

        apiCalls = 0;

        var t0 = new Date().getTime();
        var oldRows = before(ids);
        var beforeMs = new Date().getTime() - t0;
        var beforeCalls = apiCalls;

        apiCalls = 0;

        var t1 = new Date().getTime();
        var newRows = after(ids);
        var afterMs = new Date().getTime() - t1;
        var afterCalls = apiCalls;

        var same =
            JSON.stringify(normalize(oldRows)) ===
            JSON.stringify(normalize(newRows));

        var missing = newRows.some(function (row) {
            return row === null;
        });

        var callReduction =
            ((beforeCalls - afterCalls) / beforeCalls) * 100;

        gs.info('===== GIS PERFORMANCE COMPARISON =====');

        gs.info('Requested Object IDs: ' + ids.length);

        gs.info('----- BEFORE OPTIMIZATION -----');
        gs.info('REST API Calls: ' + beforeCalls);
        gs.info('Execution Time: ' + beforeMs + ' ms');

        gs.info('----- AFTER OPTIMIZATION -----');
        gs.info('REST API Calls: ' + afterCalls);
        gs.info('Execution Time: ' + afterMs + ' ms');

        gs.info('----- VALIDATION RESULTS -----');

        gs.info('Identical Attributes: ' + same);
        gs.info('Missing Records: ' + missing);

        gs.info('API Call Reduction: ' +
            callReduction.toFixed(2) + '%');

        if (beforeMs > 0) {

            var improvement =
                ((beforeMs - afterMs) / beforeMs) * 100;

            gs.info('Execution Time Reduction: ' +
                improvement.toFixed(2) + '%');
        }

        if (!same || missing) {
            throw new Error('Data validation failed');
        }

        gs.info('Validation: PASSED');
    }

    // Execute the comparison
    try {

        compare([1, 2, 3]);

    } catch (e) {

        gs.error('GIS Comparison Failed: ' + e.message);
    }

})();
```

**Observed output — combined performance comparison**

![Observed output — combined performance comparison](screenshots/04-performance-comparison.png)

### Validation criteria
- Both implementations must use the identical GIS endpoint, object IDs, and fields. Check that the comparison reports identical attributes and no missing records.
- Record actual before- and after-elapsed time and request counts. Repeat equivalent runs; use approved test data and vary run order to reduce caching effects.
- An error means the comparison is not complete. Record the failure and investigate the exact endpoint or response before claiming improvement.

## 7. Execution Results and Technical Findings

### Before and After Comparison

| Measure | Before | After |
| --- | --- | --- |
| REST API calls for three IDs | 3 | 1 |
| Records requested | 3 | 3 |
| Elapsed time (combined comparison) | 521 ms | 83 ms |
| Identical attributes | Baseline | True |
| Missing records | None (identical attributes) | False |
| Validation | — | Passed |

The combined test reduced the request count from three to one (66.67%) and elapsed time from 521 ms to 83 ms (84.07%). The results are from a single developer-instance run; repeat equivalent tests and vary run order before treating the measured reduction as a production performance expectation. Earlier standalone runs reported 547 ms before and 490 ms after; timing varies with network conditions and caching.

### Technical Issues Identified and Resolution Steps
- Placeholder hostname: the original request did not leave ServiceNow because the hostname was invalid. Replaced it with an authorized sample endpoint.
- Service not found: the first sample returned a different service reference and a not-found error. Switched to the published NaturalDisasters_Earthquakes layer; the next execution returned HTTP 200.

The scope diagnostic from CompositeOutboundURIChecker appeared on both successful and unsuccessful runs. It alone did not establish the cause of a GIS outage.

## 8. ServiceNow Incident Management and Resolution Workflow

Create or open the authorized incident using the Incidents list in ServiceNow. In a PDI, use a dedicated test incident. This workflow requires no external API client.

| Activity | Action within ServiceNow |
| --- | --- |
| Create incident | Enter a short description, affected GIS service or configuration item, symptoms, business impact, and assignment group. |
| Assess priority | Use the configured impact/urgency matrix. Propose or declare a major incident only if criteria and roles permit it. |
| Investigate | Record REST endpoint, HTTP response and relevant measurements in internal work notes. Do not include tokens or restricted data. |
| Resolve | Record confirmed cause, mitigation and verification results; use the approved resolution state, required fields and workflow. |
| Review | Link a problem record and document follow-up actions. |

### ServiceNow Test Incident Creation Script

The following script **creates a new test incident**. Run it only in an authorized developer/test instance and only once to avoid duplicates. It may trigger configured incident workflows; priority, mandatory fields and state depend on instance configuration. Verify the incident using the separate read-only script below.

```javascript
(function () {

    var inc = new GlideRecordSecure('incident');
    inc.initialize();

    inc.setValue('short_description',
        'GIS Server Performance Degradation');

    inc.setValue('description',
        'GIS application performance investigation involving ' +
        'repeated outbound REST API requests from ServiceNow ' +
        'to the ArcGIS Feature Server. Test incident.');

    inc.setValue('impact', '1');
    inc.setValue('urgency', '1');
    inc.setValue('state', '2');
    inc.setValue('caller_id', gs.getUserID());

    if (!inc.canCreate()) {
        gs.error('Permission denied: Cannot create incident');
        return;
    }

    var sysId = inc.insert();

    if (sysId) {

        gs.info('===== GIS INCIDENT CREATED =====');
        gs.info('Incident Number: ' + inc.getValue('number'));
        gs.info('Description: ' + inc.getValue('short_description'));
        gs.info('Priority: ' + inc.getDisplayValue('priority'));
        gs.info('State: ' + inc.getDisplayValue('state'));
        gs.info('Sys ID: ' + sysId);

    } else {

        gs.error('Incident creation failed');

    }

})();
```

**Observed output — test incident creation**

![Observed output — test incident creation](screenshots/05-incident-creation.png)

### ServiceNow Incident Retrieval and Verification Script

After creating the incident, replace the placeholder below with its generated number. This separate script is read-only.

```javascript
(function () {
    var number = 'REPLACE_WITH_ACTUAL_INCIDENT_NUMBER';
    var inc = new GlideRecordSecure('incident');
    if (inc.get('number', number)) {
        gs.info('Incident: ' + inc.getValue('number'));
        gs.info('Description: ' + inc.getValue('short_description'));
        gs.info('Priority: ' + inc.getDisplayValue('priority'));
        gs.info('State: ' + inc.getDisplayValue('state'));
    } else {
        gs.info('Incident not found or not accessible');
    }
})();
```

### Incident Investigation

GIS feature-layer validation returned HTTP 200. The combined comparison reduced outbound requests from 3 to 1 and elapsed time from 521 ms to 83 ms. Returned attributes were identical and no records were missing. The test incident was created with priority 1 and state In Progress. No live corporate outage or production restoration was verified.

Use an approved change and rollback plan before deploying an optimization in production.

## 9. Root Cause Analysis and Preventive Measures

After restoration of a real incident, use Problem Management in ServiceNow to track root cause and preventive actions.

| Review area | Evidence or preventive action |
| --- | --- |
| Root cause | Confirm the repeated-request pattern from outbound request logs and controlled comparisons. Investigate any other detected issue, such as authentication or connectivity. |
| Permanent fix | Replace individual lookups with bounded batch retrieval and preserve original output and access controls. |
| Service restoration | Validate feature requests, map rendering, user workflow and authorized access. A healthy metadata request alone does not prove restoration. |
| Detection and prevention | Record and monitor response time and error rate; test increasing approved volumes and handle transfer limits. |
| Release and follow-up | Complete peer review, change approval, rollback planning and PIR action tracking in ServiceNow. |

