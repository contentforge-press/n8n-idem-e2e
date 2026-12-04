# E2E evidence

- run: https://github.com/contentforge-press/n8n-idem-e2e/actions/runs/47383245874
- commit: a15861465c2e9b45db94770c41b54c09d34b7644
- time_utc: 2026-12-04T17:06:55Z
- verdict: verdict=FAIL

## runner
```
cpu_cores=4
mem_mb=15983
image=n8nio/n8n:1.123.103
Docker version 29.4.2, build 055a478
```

## import
```
Starting migration AddWorkflowDescriptionColumn1762177736257
Finished migration AddWorkflowDescriptionColumn1762177736257
Starting migration BackfillMissingWorkflowHistoryRecords1762763704614
Finished migration BackfillMissingWorkflowHistoryRecords1762763704614
Starting migration AddIsGlobalColumnToCredentialsTable1762771954619
Finished migration AddIsGlobalColumnToCredentialsTable1762771954619
Starting migration AddWorkflowHistoryAutoSaveFields1762847206508
Finished migration AddWorkflowHistoryAutoSaveFields1762847206508
Starting migration AddActiveVersionIdColumn1763047800000
Finished migration AddActiveVersionIdColumn1763047800000
Starting migration ChangeOAuthStateColumnToUnboundedVarchar1763572724000
Finished migration ChangeOAuthStateColumnToUnboundedVarchar1763572724000
Starting migration CreateBinaryDataTable1763716655000
Finished migration CreateBinaryDataTable1763716655000
Starting migration CreateWorkflowPublishHistoryTable1764167920585
Finished migration CreateWorkflowPublishHistoryTable1764167920585
Starting migration BackfillMissingWorkflowHistoryRecords1765448186933
Finished migration BackfillMissingWorkflowHistoryRecords1765448186933
Starting migration AddInsightsRawTimestampIdIndex1784000000004
Finished migration AddInsightsRawTimestampIdIndex1784000000004
Starting migration AddResumeAttemptsToExecutionEntity1793553583760
Finished migration AddResumeAttemptsToExecutionEntity1793553583760
Importing 1 workflows...
Successfully imported 1 workflow.
Permissions 0644 for n8n settings file /home/node/.n8n/config are too wide. This is ignored for now, but in the future n8n will attempt to change the permissions automatically. To automatically enforce correct permissions now set N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true (recommended), or turn this check off set N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=false.
Activating all workflows
Activation or deactivation will not take effect if n8n is running.
Please restart n8n for changes to take effect if n8n is currently running.
Permissions 0644 for n8n settings file /home/node/.n8n/config are too wide. This is ignored for now, but in the future n8n will attempt to change the permissions automatically. To automatically enforce correct permissions now set N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true (recommended), or turn this check off set N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=false.
fow97yryQwaVFulO|01 Idempotency Gate (self-hosted 1.x)
```

## webhook probe
```
probe_final=404
```

## replay
```
req 1 | http=404 | <!DOCTYPE html><html lang="en"><head><meta charset="utf-8"><title>Error</title></head><body><pre>Cannot POST /webhook/idem-demo</pre></body></html>
req 2 | http=404 | <!DOCTYPE html><html lang="en"><head><meta charset="utf-8"><title>Error</title></head><body><pre>Cannot POST /webhook/idem-demo</pre></body></html>
req 3 | http=404 | <!DOCTYPE html><html lang="en"><head><meta charset="utf-8"><title>Error</title></head><body><pre>Cannot POST /webhook/idem-demo</pre></body></html>
req 4 | http=404 | <!DOCTYPE html><html lang="en"><head><meta charset="utf-8"><title>Error</title></head><body><pre>Cannot POST /webhook/idem-demo</pre></body></html>
req 5 | http=404 | <!DOCTYPE html><html lang="en"><head><meta charset="utf-8"><title>Error</title></head><body><pre>Cannot POST /webhook/idem-demo</pre></body></html>
req 6 | http=404 | <!DOCTYPE html><html lang="en"><head><meta charset="utf-8"><title>Error</title></head><body><pre>Cannot POST /webhook/idem-demo</pre></body></html>
req 7 | http=404 | <!DOCTYPE html><html lang="en"><head><meta charset="utf-8"><title>Error</title></head><body><pre>Cannot POST /webhook/idem-demo</pre></body></html>
req 8 | http=404 | <!DOCTYPE html><html lang="en"><head><meta charset="utf-8"><title>Error</title></head><body><pre>Cannot POST /webhook/idem-demo</pre></body></html>
req 9 | http=404 | <!DOCTYPE html><html lang="en"><head><meta charset="utf-8"><title>Error</title></head><body><pre>Cannot POST /webhook/idem-demo</pre></body></html>
req 10 | http=404 | <!DOCTYPE html><html lang="en"><head><meta charset="utf-8"><title>Error</title></head><body><pre>Cannot POST /webhook/idem-demo</pre></body></html>
control | <!DOCTYPE html><html lang="en"><head><meta charset="utf-8"><title>Error</title></head><body><pre>Cannot POST /webhook/idem-demo</pre></body></html>
```

## result (written skipped other)
```
0 0 10
```
