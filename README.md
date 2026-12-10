# TD/OMS API

In order to use the TD/OMS REST API, the rest server must be configured and started. [How this is done is described on our wiki](https://remainsoftware.com/wiki/index.php?title=OCTO:Open_Core_for_Technology_Orchestration#Getting_Started).

## Usage

The TD/OMS Rest API's follow the OAS3 specification. Links to the swagger editor can be found below for each API.

### [Login Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/LoginService.json)

Use the [REST Login Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/LoginService.json) to retrieve a JWT token for further communication.

<details><summary>Request</summary>
	
```
curl -X 'POST' \
  'https://plato.remainsoftware.com:45111/OMSRUN51/OMGAUTH/login' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{
  "password": "password",
  "email_or_username": "user"
}'
```
</details>

<details><summary>Response</summary>
	
``` json
{
  "token": "token"
}
```
</details>

### [Database Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/DatabaseService.json)

Use [this API](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/DatabaseService.json) to access the database. The database tables and fields are described in our data dictionary file OMDDI.

<details><summary>Request</summary>

```shell
curl -X 'POST' \
  'https://plato.remainsoftware.com:45111/OMSRUN51/OMRDBA/get' \
  -H 'accept: application/json' \
  -H 'Authorization: Bearer token' \
  -H 'Content-Type: application/json' \
  -d '{
  "listInput": {
    "pageNumber": 1,
    "returnTotalRecords": true,
    "recordsPerPage": 50,
    "returnFields": [
      "applicationCode",
      "fixNumber",
      "shortFixDescription",
      "programmer"
    ],
    "table": "OMXFix",
    "fieldSelections": [
      {
        "field": "programmer",
        "value": "WIM",
        "operator": "EQ"
      },
      {
        "field": "fixStatus",
        "value": "*CMP",
        "operator": "NE"
      },
      {
        "field": "applicationCode",
        "value": "KE170",
        "operator": "EQ"
      }
    ]
  },
  "sortFields": [
    {
      "fieldName": "fixNumber",
      "sortBy": "desc"
    }
  ],
  "returnExtendedMessageText": true
}'
```
</details>

<details><summary>Response</summary>

``` json
{
  "returnStatus": {
    "status": "*NORM",
    "messages": [],
    "fieldMessages": []
  },
  "listStatus": {
    "totalRecords": 8,
    "recordsReturned": 8,
    "pageNumber": 1
  },
  "records": [
    {
      "applicationCode": "KE170",
      "fixNumber": "T0229",
      "shortFixDescription": "Import History for PCR",
      "programmer": "WIM"
    },
    {
      "applicationCode": "KE170",
      "fixNumber": "T0227",
      "shortFixDescription": "Problems with session refresh",
      "programmer": "WIM"
    },
    {
      "applicationCode": "KE170",
      "fixNumber": "T0201",
      "shortFixDescription": "I02985 - Authority check must include supl grps",
      "programmer": "WIM"
    },
    {
      "applicationCode": "KE170",
      "fixNumber": "T0187",
      "shortFixDescription": "Allow for managed deployments",
      "programmer": "WIM"
    },
    {
      "applicationCode": "KE170",
      "fixNumber": "T0155",
      "shortFixDescription": "Refactor OMO001_2 Part 1",
      "programmer": "WIM"
    },
    {
      "applicationCode": "KE170",
      "fixNumber": "T0153",
      "shortFixDescription": "SBSVAROMS Issue",
      "programmer": "WIM"
    },
    {
      "applicationCode": "KE170",
      "fixNumber": "T0014",
      "shortFixDescription": "TimeFlash: OMQRTVTF does not handle dups",
      "programmer": "WIM"
    },
    {
      "applicationCode": "KE170",
      "fixNumber": "T0002",
      "shortFixDescription": "Missing objects after STRFOF",
      "programmer": "WIM"
    }
  ],
  "fileName": "Fix"
}
```
</details>

### [Task Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/TaskService.json)

Use [this API](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/TaskService.json) for task actions.

</details>

<details><summary>Request</summary>

``` shell
curl -X 'POST' \
  'https://plato.remainsoftware.com:45311/OMXSMP/OMQRTA/add' \
  -H 'accept: application/json' \
  -H 'Authorization: Bearer token' \
  -H 'Content-Type: application/json' \
  -d '{
  "interfaceLevel": "V3R0M0",
  "addProcessingOptions": {
    "sendMessageToProgrammer": "1",
    "updateDb": "1",
    "updateBuffer": "1"
  },
  "addData": {
    "applicationCode": "XMP",
    "fixNumber": "*GEN",
    "fixType": "*SAME",
    "release": "*SAME",
    "priorityNumeric": "*SAME",
    "programmer": "*SAME",
    "expectedStartDate": -1,
    "expectedCompletionDate": -1,
    "expectedDevEndDate": -1,
    "expectedNumberOfHours": -1,
    "shortFixDescription": "The task is added.",
    "freeUserSpace": "*SAME",
    "pathCode": "*SAME",
    "longDescription": ""
  }
}'
```
</details>

<details><summary>Response</summary>
	
``` json
{
  "messages": {
    "messageFile": "OMSAPI",
    "messageID": "OMQ2011",
    "messageType": "",
    "messageData": "XMP  XT0588",
    "field": "",
    "messageText": "Action for fix XT0588 in application XMP completed normally"
  },
  "status": "*NORM",
  "taskResponseData": {
    "applicationCode": "XMP",
    "fixNumber": "XT0588",
    "fixType": "C",
    "release": "MS03",
    "developmentExitCount": 0,
    "reasonCode": "",
    "fixStatus": "*NEW",
    "priorityNumeric": "5",
    "programmer": "ALICE",
    "expectedStartDate": 1240917,
    "realizedStartDate": 0,
    "expectedCompletionDate": 1240917,
    "realizedCompletionDate": 0,
    "expectedDevEndDate": 1240917,
    "realizedDevEndDate": 0,
    "expectedNumberOfHours": 0,
    "realizedNumberOfHours": 0,
    "shortFixDescription": "Description of the task.",
    "numberOfRatificationGrps": 0,
    "ratificationCount": 0,
    "rejectedIndicator": "0",
    "freeUserSpace": "",
    "pathCode": "MAIN",
    "commentCount": 0,
    "completedSolutionsCount": 0,
    "activeSolutionCount": 0,
    "linkedItemsCount": 0,
    "linkedRequestsCount": 0,
    "priorityValueDescription": "Normal priority",
    "typeValueDescription": "Change",
    "reasonValueDescription": "",
    "taskURI": "https://octo.remainsoftware.com/org/Remain/?handle=tdoms/tasks/XMP/XT0588&config=Example",
    "activeJobsCount": 0
  },
  "longDescription": ""
}
```
</details>

### [New Object Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/NewObjectService.json)

Use [this API](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/NewObjectService.json) to create a new object and attach it to a task.

</details>

<details><summary>Request</summary>

``` shell

curl -X 'POST' \
  'https://plato.remainsoftware.com:45311/OMSXMP/OMQRNO/add' \
  -H 'accept: application/json' \
  -H 'Authorization: Bearer token' \
  -H 'Content-Type: application/json' \
  -d '{
  "newSourceLibrary": "OMHD_DEV",
  "newObjectType": "*PGM",
  "newDetail": "",
  "environmentCode": "*DEV",
  "newSourceFile": "QCLLESRC",
  "newDescription": "This is my new object",
  "newObjectLibrary": "OMHD_DEV",
  "newObjectTemplate": "Control Language program",
  "newAttribute": "RPGLE",
  "newSourceAttribute": "RPGLE",
  "task": "XT0588",
  "temporaryOrVirtualObject": "0",
  "newObject": "XT0588CL",
  "newSourceMember": "XT0588CL",
  "applicationCode": "XMP"
}'
```
</details>

<details><summary>Response</summary>
	
``` json
{
  "status": "*NORM",
  "message": {
    "messageFile": "OMSAPI",
    "messageId": "OMQ1043",
    "messageData": "XT0588CL    *PGM     XT0588",
    "messageText": "New object XT0588CL, type *PGM added to task XT0588. &N Cause . . . . . :   You have connected object XT0588CL type *PGM to task XT0588. &N Recovery. . . . :   No recovery necessary. This is an informational message."
  }
}
```
</details>

### [Build Queue Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/BuildQueueService.json)

Use [this API](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/BuildQueueService.json) to add an object to the build queue.

<details><summary>Request. Add all task objects to the compile queue</summary>

``` shell
curl -X 'POST' \
  'https://plato.remainsoftware.com:45311/OMSXMP/OMQRSQ/queue' \
  -H 'accept: application/json' \
  -H 'Authorization: Bearer token' \
  -H 'Content-Type: application/json' \
  -d '{
  "applicationCode": "XMP",
  "taskNumber": "XT0588",
  "processingArray": {
    "clearAll": false
  }
}'
```
</details>

<details><summary>Response</summary>
	
``` json
{
  "messages": {
    "messageFile": "OMSAPI",
    "messageId": "OMQF305",
    "messageType": "",
    "messageData": "XMP  XT0588",
    "field": "",
    "messageText": "All objects added to the build queue for application XMP fix XT0588. Cause . . . . . :   Objects added to the build queue succesfully. &N Recovery. . . . :   No recovery necessary. This is an informational message."
  },
  "status": "*NORM"
}
```
</details>

<details><summary>Request. Release the compile queue</summary>

``` shell
curl -X 'POST' \
  'https://plato.remainsoftware.com:45311/OMSXMP/OMQRSQ/release' \
  -H 'accept: application/json' \
  -H 'Authorization: Bearer token' \
  -H 'Content-Type: application/json' \
  -d '{
  "applicationCode": "XMP",
  "taskNumber": "XT0588",
  "processingArray": {
    "clearAll": false
  }
}'
```
</details>

<details><summary>Response</summary>
	
``` json
{
  "messages": {
    "messageFile": "OMSAPI",
    "messageId": "OMQF303",
    "messageType": "E",
    "messageData": "XMP  XT0588",
    "field": "",
    "messageText": "Compile queue processed for application XMP task XT0588. Cause . . . . . :   The compile queue is processed succesfully. &N Recovery. . . . :   No recovery necessary. This is an informational message."
  },
  "status": "*NORM"
}
```
</details>

<details><summary>Request. Fetch the compile results</summary>

``` shell
curl -X 'POST' \
  'https://plato.remainsoftware.com:45311/OMSXMP/OMRDBA/get' \
  -H 'accept: application/json' \
  -H 'Authorization: Bearer token' \
  -H 'Content-Type: application/json' \
  -d '{
  "listInput": {
    "pageNumber": 1,
    "returnTotalRecords": true,
    "recordsPerPage": 50,
    "returnFields": [
      "objectCode",
      "objectLibrary",
      "objectType",
      "createStatus",
      "jobNumber",
      "jobName",
      "userIDOrUserClass"
    ],
    "table": "OMXCreateMonitor",
    "fieldSelections": [
      {
        "field": "applicationCode",
        "value": "XMP",
        "operator": "EQ"
      },
      {
        "field": "fixNumber",
        "value": "XT0588",
        "operator": "EQ"
      }
    ]
  },
  "sortFields": [
    {
      "fieldName": "objectCode",
      "sortBy": "asc"
    }
  ],
  "returnExtendedMessageText": true
}'
```
</details>

<details><summary>Response</summary>
	
``` json
{
  "returnStatus": {
    "status": "*NORM",
    "messages": [],
    "fieldMessages": []
  },
  "listStatus": {
    "totalRecords": 1,
    "recordsReturned": 1,
    "pageNumber": 1
  },
  "records": [
    {
      "objectCode": "XT0588CL",
      "objectLibrary": "OMHD_DEV",
      "objectType": "*PGM",
      "createStatus": "*TERM",
      "jobNumber": 989956,
      "jobName": "XT0588CL",
      "userIDOrUserClass": "WIM"
    }
  ],
  "fileName": "CreateMonitor"
}
```
</details>

### [Compilation Event Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/CompilationEventService.json)

Use [this API](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/CompilationEventService.json) to fetch the event file records with the compile errors. The event file raw records can be parsed using the IBM i Event File Parser on NPM.

<details><summary>Request</summary>
	
``` shell
curl -X 'POST' \
  'https://plato.remainsoftware.com:45311/OMSXMP/OMQREV/getRawRecords' \
  -H 'accept: application/json' \
  -H 'Authorization: Bearer token' \
  -H 'Content-Type: application/json' \
  -d '{
  "pageNumber": 1,
  "memberName": "XT0588CL",
  "library": "OMHD_DEV"
}'
```
</details>

<details><summary>Response</summary>
	
``` json
{
  "status": "*NORM",
  "totalNumberOfRecords": 6,
  "data": [
    {
      "record": "TIMESTAMP  0 20250315210435"
    },
    {
      "record": "PROCESSOR  0 000 1"
    },
    {
      "record": "FILEID     0 001 000000 027 OMHD_DEV/QCLLESRC(XT0588CL) 20250315210433 0"
    },
    {
      "record": "ERROR      0 001 1 000002 000002 000 000002 000 CPD0727 S 40 116 Variable &TEST is referred to but not declared."
    },
    {
      "record": "ERROR      0 001 1 000003 000003 000 000003 000 CPD0792 W 10 116 No data areas, variables, or labels used in program."
    },
    {
      "record": "FILEEND    0 001 000000"
    }
  ]
}
```
</details>


### [Transfer Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/TransferService.json)

Use [this API](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/TransferService.json) to push tasks or single objects through the cycle.

<details><summary>Request. Prepare a transfer.</summary>
	
``` shell
curl -X 'POST' \
  'https://plato.remainsoftware.com:45011/OMS/OMQRTO/prepare' \
  -H 'accept: application/json' \
  -H 'Authorization: Bearer token' \
  -H 'Content-Type: application/json' \
  -d '{
  "action": "move",
  "application": "XMP",
  "taskNumber": "XT0588",
  "fromEnvironment": "*DEV",
  "toEnvironment": "*TST",
  "confirmation": true
}'
```
</details>

<details><summary>Response</summary>
	
``` json
curl -X 'POST' \
  'https://plato.remainsoftware.com:45311/OMSXMP/OMQRTO/prepare' \
  -H 'accept: application/json' \
  -H 'Authorization: Bearer token' \
  -H 'Content-Type: application/json' \
  -d '{
  "action": "move",
  "application": "XMP",
  "taskNumber": "XT0588",
  "fromEnvironment": "*DEV",
  "toEnvironment": "*TST",
  "confirmation": true
}'
```
</details>

<details><summary>Request. Execute the transfer.</summary>
	
``` shell
curl -X 'POST' \
  'https://plato.remainsoftware.com:45311/OMSXMP/OMQRTO/execute' \
  -H 'accept: application/json' \
  -H 'Authorization: Bearer token' \
  -H 'Content-Type: application/json' \
  -d '{
  "transferNumber": "OT951200"
}'
```
</details>

<details><summary>Response</summary>
	
``` json
{
  "job": {
    "jobName": "OM050537",
    "userName": "WIM",
    "jobNumber": 990243
  },
  "transferNumber": "OM050537"
}
```
</details>


## The TD/OMS Rest APIs 
* [Branch Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/BranchService.json)
* [Build Queue Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/BuildQueueService.json)
* [Comment Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/CommentService.json)
* [Compilation Event Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/CompilationEventService.json)
* [Compile Override Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/CompileOverrideService.json)
* [Connection List Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/ConnectionListService.json)
* [Conversion Definition Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/ConversionDefinitionService.json)
* [Dashboard Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/DashboardService.json)
* [Database Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/DatabaseService.json)
* [Impact Analysis Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/ImpactAnalysisService.json)
* [Information Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/InformationService.json)
* [Label Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/LabelService.json)
* [Load Components Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/LoadComponentsService.json)
* [Login Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/LoginService.json)
* [Log Message Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/refs/heads/main/LogMessageService.json)
* [Managed Deployment Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/refs/heads/main/ManagedDeploymentService.json)
* [New Object Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/NewObjectService.json)
* [New Object Template Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/refs/heads/main/NewObjectTemplateService.json)
* [Object Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/refs/heads/main/ObjectService.json)
* [Octo KanBan Provider Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/OctoKanbanProviderService.json)
* [Program Call Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/refs/heads/main/ProgramCallService.json)
* [API Generator Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/APIGeneratorService.json)
* [Remote Job Monitor Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/refs/heads/main/RemoteJobMonitorService.json)
* [Request Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/RequestService.json)
* [Retrieve Command Definition Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/RetrieveCommandDefinitionService.json)
* [Solution Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/SolutionService.json)
* [Source Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/SourceService.json)
* [Spool File Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/SpoolFileService.json)
* [Task Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/TaskService.json)
* [Transfer Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/TransferService.json)
* [User Defined Variable Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/refs/heads/main/UserDefinedVariableService.json)
* [User Options Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/refs/heads/main/UserOptionsService.json)
* [Version Conflict Service](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/RemainSoftware/tdomsapi/main/VersionConflictService.json)
