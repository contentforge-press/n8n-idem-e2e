# E2E evidence

- run: https://github.com/contentforge-press/n8n-idem-e2e/actions/runs/47384606491
- commit: 7a3d4289f6eb13170a0df6eb3c4c8d7a7eca833f
- time_utc: 2026-12-04T17:14:20Z
- verdict: verdict=PASS

## runner
```
cpu_cores=4
mem_mb=15983
image=n8nio/n8n:1.123.103
Docker version 29.4.2, build 055a478
```
## import
```
Unable to find image 'n8nio/n8n:1.123.103' locally
1.123.103: Pulling from n8nio/n8n
5caad678056c: Pulling fs layer
012e955f887c: Pulling fs layer
d880364b2705: Pulling fs layer
4907f4f6eb4a: Pulling fs layer
9ed34a4e1784: Pulling fs layer
c605f2d2de13: Pulling fs layer
5bba59ab9b08: Pulling fs layer
e2e5036036f3: Pulling fs layer
5a686d0d9444: Pulling fs layer
3c839b3458ff: Pulling fs layer
adc467b4a222: Pulling fs layer
7e111a52853d: Pulling fs layer
0ccc62dda694: Pulling fs layer
4f4fb700ef54: Pulling fs layer
8e8b3a3dc02f: Pulling fs layer
eb7e5951b5fc: Pulling fs layer
9cb01a282b64: Pulling fs layer
292a459e2f26: Pulling fs layer
2f5c4dcd4d1f: Pulling fs layer
4f4fb700ef54: Pulling fs layer
1d5ec72e5070: Pulling fs layer
80cefa759f69: Pulling fs layer
4f4fb700ef54: Already exists
012e955f887c: Download complete
5bba59ab9b08: Download complete
e2e5036036f3: Download complete
c605f2d2de13: Download complete
9ed34a4e1784: Download complete
d880364b2705: Download complete
3c839b3458ff: Download complete
0ccc62dda694: Download complete
80cefa759f69: Download complete
2f5c4dcd4d1f: Download complete
4907f4f6eb4a: Download complete
9cb01a282b64: Download complete
7e111a52853d: Download complete
3c839b3458ff: Pull complete
adc467b4a222: Download complete
f76a492b0d6b: Download complete
5a686d0d9444: Download complete
8e8b3a3dc02f: Download complete
292a459e2f26: Download complete
1d5ec72e5070: Download complete
5caad678056c: Download complete
eb7e5951b5fc: Download complete
c605f2d2de13: Pull complete
9ed34a4e1784: Pull complete
4907f4f6eb4a: Pull complete
5caad678056c: Pull complete
0ccc62dda694: Pull complete
9cb01a282b64: Pull complete
5a686d0d9444: Pull complete
eb7e5951b5fc: Pull complete
4f4fb700ef54: Pull complete
e2e5036036f3: Pull complete
d880364b2705: Pull complete
1d5ec72e5070: Pull complete
2f5c4dcd4d1f: Pull complete
adc467b4a222: Pull complete
5bba59ab9b08: Pull complete
7e111a52853d: Pull complete
292a459e2f26: Pull complete
80cefa759f69: Pull complete
8e8b3a3dc02f: Pull complete
012e955f887c: Pull complete
Digest: sha256:12856a1627251a19848b58d9a98e608b376ba0566bb5d95ed9bacb68e4a1722a
Status: Downloaded newer image for n8nio/n8n:1.123.103
No encryption key found - Auto-generating and saving to: /home/node/.n8n/config
Permissions 0644 for n8n settings file /home/node/.n8n/config are too wide. This is ignored for now, but in the future n8n will attempt to change the permissions automatically. To automatically enforce correct permissions now set N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true (recommended), or turn this check off set N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=false.
Migrations in progress, please do NOT stop the process.
Starting migration InitialMigration1588102412422
Finished migration InitialMigration1588102412422
Starting migration WebhookModel1592445003908
Finished migration WebhookModel1592445003908
Starting migration CreateIndexStoppedAt1594825041918
Finished migration CreateIndexStoppedAt1594825041918
Starting migration MakeStoppedAtNullable1607431743769
Finished migration MakeStoppedAtNullable1607431743769
Starting migration AddWebhookId1611071044839
Finished migration AddWebhookId1611071044839
Starting migration CreateTagEntity1617213344594
Finished migration CreateTagEntity1617213344594
Starting migration UniqueWorkflowNames1620821879465
Finished migration UniqueWorkflowNames1620821879465
Starting migration AddWaitColumn1621707690587
Finished migration AddWaitColumn1621707690587
Starting migration UpdateWorkflowCredentials1630330987096
Finished migration UpdateWorkflowCredentials1630330987096
Starting migration AddExecutionEntityIndexes1644421939510
Finished migration AddExecutionEntityIndexes1644421939510
Starting migration CreateUserManagement1646992772331
Finished migration CreateUserManagement1646992772331
Starting migration LowerCaseUserEmail1648740597343
Finished migration LowerCaseUserEmail1648740597343
Starting migration CommunityNodes1652254514001
Finished migration CommunityNodes1652254514001
Starting migration AddUserSettings1652367743993
Finished migration AddUserSettings1652367743993
Starting migration AddAPIKeyColumn1652905585850
Finished migration AddAPIKeyColumn1652905585850
Starting migration IntroducePinData1654089251344
Finished migration IntroducePinData1654089251344
Starting migration AddNodeIds1658930531669
Finished migration AddNodeIds1658930531669
Starting migration AddJsonKeyPinData1659888469333
Finished migration AddJsonKeyPinData1659888469333
Starting migration CreateCredentialsUserRole1660062385367
Finished migration CreateCredentialsUserRole1660062385367
Starting migration CreateWorkflowsEditorRole1663755770892
Finished migration CreateWorkflowsEditorRole1663755770892
Starting migration WorkflowStatistics1664196174000
Finished migration WorkflowStatistics1664196174000
Starting migration CreateCredentialUsageTable1665484192211
Finished migration CreateCredentialUsageTable1665484192211
Starting migration RemoveCredentialUsageTable1665754637024
Finished migration RemoveCredentialUsageTable1665754637024
Starting migration AddWorkflowVersionIdColumn1669739707124
Finished migration AddWorkflowVersionIdColumn1669739707124
Starting migration AddTriggerCountColumn1669823906993
Finished migration AddTriggerCountColumn1669823906993
Starting migration MessageEventBusDestinations1671535397530
Finished migration MessageEventBusDestinations1671535397530
Starting migration RemoveWorkflowDataLoadedFlag1671726148419
Finished migration RemoveWorkflowDataLoadedFlag1671726148419
Starting migration DeleteExecutionsWithWorkflows1673268682475
Finished migration DeleteExecutionsWithWorkflows1673268682475
Starting migration AddStatusToExecutions1674138566000
Finished migration AddStatusToExecutions1674138566000
Starting migration CreateLdapEntities1674509946020
Finished migration CreateLdapEntities1674509946020
Starting migration PurgeInvalidWorkflowConnections1675940580449
Finished migration PurgeInvalidWorkflowConnections1675940580449
Starting migration MigrateExecutionStatus1676996103000
Finished migration MigrateExecutionStatus1676996103000
Starting migration UpdateRunningExecutionStatus1677237073720
Finished migration UpdateRunningExecutionStatus1677237073720
Starting migration CreateVariables1677501636752
Finished migration CreateVariables1677501636752
Starting migration CreateExecutionMetadataTable1679416281777
Finished migration CreateExecutionMetadataTable1679416281777
Starting migration AddUserActivatedProperty1681134145996
Finished migration AddUserActivatedProperty1681134145996
Starting migration RemoveSkipOwnerSetup1681134145997
Finished migration RemoveSkipOwnerSetup1681134145997
Starting migration MigrateIntegerKeysToString1690000000002
Finished migration MigrateIntegerKeysToString1690000000002
Starting migration SeparateExecutionData1690000000010
Finished migration SeparateExecutionData1690000000010
Starting migration FixMissingIndicesFromStringIdMigration1690000000020
Finished migration FixMissingIndicesFromStringIdMigration1690000000020
Starting migration RemoveResetPasswordColumns1690000000030
Finished migration RemoveResetPasswordColumns1690000000030
Starting migration AddMfaColumns1690000000030
Finished migration AddMfaColumns1690000000030
Starting migration CreateWorkflowNameIndex1691088862123
Finished migration CreateWorkflowNameIndex1691088862123
Starting migration CreateWorkflowHistoryTable1692967111175
Finished migration CreateWorkflowHistoryTable1692967111175
Starting migration ExecutionSoftDelete1693491613982
Finished migration ExecutionSoftDelete1693491613982
Starting migration DisallowOrphanExecutions1693554410387
Finished migration DisallowOrphanExecutions1693554410387
Starting migration AddWorkflowMetadata1695128658538
Finished migration AddWorkflowMetadata1695128658538
Starting migration ModifyWorkflowHistoryNodesAndConnections1695829275184
Finished migration ModifyWorkflowHistoryNodesAndConnections1695829275184
Starting migration AddGlobalAdminRole1700571993961
Finished migration AddGlobalAdminRole1700571993961
Starting migration DropRoleMapping1705429061930
Finished migration DropRoleMapping1705429061930
Starting migration RemoveFailedExecutionStatus1711018413374
Finished migration RemoveFailedExecutionStatus1711018413374
Starting migration MoveSshKeysToDatabase1711390882123
[MoveSshKeysToDatabase1711390882123] No SSH keys in filesystem, skipping
Finished migration MoveSshKeysToDatabase1711390882123
Starting migration RemoveNodesAccess1712044305787
Finished migration RemoveNodesAccess1712044305787
Starting migration CreateProject1714133768519
Finished migration CreateProject1714133768519
Starting migration MakeExecutionStatusNonNullable1714133768521
Finished migration MakeExecutionStatusNonNullable1714133768521
Starting migration AddActivatedAtUserSetting1717498465931
Finished migration AddActivatedAtUserSetting1717498465931
Starting migration AddConstraintToExecutionMetadata1720101653148
Finished migration AddConstraintToExecutionMetadata1720101653148
Starting migration CreateInvalidAuthTokenTable1723627610222
Finished migration CreateInvalidAuthTokenTable1723627610222
Starting migration RefactorExecutionIndices1723796243146
Finished migration RefactorExecutionIndices1723796243146
Starting migration CreateAnnotationTables1724753530828
Finished migration CreateAnnotationTables1724753530828
Starting migration AddApiKeysTable1724951148974
Finished migration AddApiKeysTable1724951148974
Starting migration CreateProcessedDataTable1726606152711
Finished migration CreateProcessedDataTable1726606152711
Starting migration SeparateExecutionCreationFromStart1727427440136
Finished migration SeparateExecutionCreationFromStart1727427440136
Starting migration AddMissingPrimaryKeyOnAnnotationTagMapping1728659839644
Finished migration AddMissingPrimaryKeyOnAnnotationTagMapping1728659839644
Starting migration UpdateProcessedDataValueColumnToText1729607673464
Finished migration UpdateProcessedDataValueColumnToText1729607673464
Starting migration AddProjectIcons1729607673469
Finished migration AddProjectIcons1729607673469
Starting migration CreateTestDefinitionTable1730386903556
Finished migration CreateTestDefinitionTable1730386903556
Starting migration AddDescriptionToTestDefinition1731404028106
Finished migration AddDescriptionToTestDefinition1731404028106
Starting migration MigrateTestDefinitionKeyToString1731582748663
Finished migration MigrateTestDefinitionKeyToString1731582748663
Starting migration CreateTestMetricTable1732271325258
Finished migration CreateTestMetricTable1732271325258
Starting migration CreateTestRun1732549866705
Finished migration CreateTestRun1732549866705
Starting migration AddMockedNodesColumnToTestDefinition1733133775640
Finished migration AddMockedNodesColumnToTestDefinition1733133775640
Starting migration AddManagedColumnToCredentialsTable1734479635324
Finished migration AddManagedColumnToCredentialsTable1734479635324
Starting migration AddStatsColumnsToTestRun1736172058779
Finished migration AddStatsColumnsToTestRun1736172058779
Starting migration CreateTestCaseExecutionTable1736947513045
Finished migration CreateTestCaseExecutionTable1736947513045
Starting migration AddErrorColumnsToTestRuns1737715421462
Finished migration AddErrorColumnsToTestRuns1737715421462
Starting migration CreateFolderTable1738709609940
Finished migration CreateFolderTable1738709609940
Starting migration CreateAnalyticsTables1739549398681
Finished migration CreateAnalyticsTables1739549398681
Starting migration UpdateParentFolderIdColumn1740445074052
Finished migration UpdateParentFolderIdColumn1740445074052
Starting migration RenameAnalyticsToInsights1741167584277
Finished migration RenameAnalyticsToInsights1741167584277
Starting migration AddScopesColumnToApiKeys1742918400000
Finished migration AddScopesColumnToApiKeys1742918400000
Starting migration ClearEvaluation1745322634000
Finished migration ClearEvaluation1745322634000
Starting migration AddWorkflowStatisticsRootCount1745587087521
Finished migration AddWorkflowStatisticsRootCount1745587087521
Starting migration AddWorkflowArchivedColumn1745934666076
Finished migration AddWorkflowArchivedColumn1745934666076
Starting migration DropRoleTable1745934666077
Finished migration DropRoleTable1745934666077
Starting migration AddProjectDescriptionColumn1747824239000
Finished migration AddProjectDescriptionColumn1747824239000
Starting migration AddLastActiveAtColumnToUser1750252139166
Finished migration AddLastActiveAtColumnToUser1750252139166
Starting migration AddScopeTables1750252139166
Finished migration AddScopeTables1750252139166
Starting migration AddRolesTables1750252139167
Finished migration AddRolesTables1750252139167
Starting migration LinkRoleToUserTable1750252139168
Finished migration LinkRoleToUserTable1750252139168
Starting migration RemoveOldRoleColumn1750252139170
Finished migration RemoveOldRoleColumn1750252139170
Starting migration AddInputsOutputsToTestCaseExecution1752669793000
Finished migration AddInputsOutputsToTestCaseExecution1752669793000
Starting migration LinkRoleToProjectRelationTable1753953244168
Finished migration LinkRoleToProjectRelationTable1753953244168
Starting migration CreateDataStoreTables1754475614601
Finished migration CreateDataStoreTables1754475614601
Starting migration ReplaceDataStoreTablesWithDataTables1754475614602
Finished migration ReplaceDataStoreTablesWithDataTables1754475614602
Starting migration AddTimestampsToRoleAndRoleIndexes1756906557570
Finished migration AddTimestampsToRoleAndRoleIndexes1756906557570
Starting migration AddAudienceColumnToApiKeys1758731786132
Finished migration AddAudienceColumnToApiKeys1758731786132
Starting migration AddProjectIdToVariableTable1758794506893
Finished migration AddProjectIdToVariableTable1758794506893
Starting migration ChangeValueTypesForInsights1759399811000
Finished migration ChangeValueTypesForInsights1759399811000
Starting migration CreateChatHubTables1760019379982
Finished migration CreateChatHubTables1760019379982
Starting migration CreateChatHubAgentTable1760020000000
Finished migration CreateChatHubAgentTable1760020000000
Starting migration UniqueRoleNames1760020838000
Finished migration UniqueRoleNames1760020838000
Starting migration CreateOAuthEntities1760116750277
Finished migration CreateOAuthEntities1760116750277
Starting migration CreateWorkflowDependencyTable1760314000000
Finished migration CreateWorkflowDependencyTable1760314000000
Starting migration DropUnusedChatHubColumns1760965142113
Finished migration DropUnusedChatHubColumns1760965142113
Starting migration AddWorkflowVersionColumn1761047826451
Finished migration AddWorkflowVersionColumn1761047826451
Starting migration ChangeDependencyInfoToJson1761655473000
Finished migration ChangeDependencyInfoToJson1761655473000
Starting migration AddAttachmentsToChatHubMessages1761773155024
Finished migration AddAttachmentsToChatHubMessages1761773155024
Starting migration AddToolsColumnToChatHubTables1761830340990
Finished migration AddToolsColumnToChatHubTables1761830340990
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
EXIT_IMPORT=0
Permissions 0644 for n8n settings file /home/node/.n8n/config are too wide. This is ignored for now, but in the future n8n will attempt to change the permissions automatically. To automatically enforce correct permissions now set N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true (recommended), or turn this check off set N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=false.
Activating all workflows
Activation or deactivation will not take effect if n8n is running.
Please restart n8n for changes to take effect if n8n is currently running.
EXIT_UPDATE=0
Permissions 0644 for n8n settings file /home/node/.n8n/config are too wide. This is ignored for now, but in the future n8n will attempt to change the permissions automatically. To automatically enforce correct permissions now set N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true (recommended), or turn this check off set N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=false.
LtTa3jyllqBFfgAF|01 Idempotency Gate (self-hosted 1.x)
total 676
drwxr-xr-x    2 node     node          4096 Dec  4 17:14 .
drwxr-xr-x    1 node     node          4096 Dec  2 08:26 ..
-rw-r--r--    1 node     node            56 Dec  4 17:14 config
-rw-r--r--    1 node     node        675840 Dec  4 17:14 database.sqlite
```
## probe
```
probe_initial=200
probe_final=200
```
## workflow list after start
```
2026-12-04T17:14:18.078Z | warn  | Permissions 0644 for n8n settings file /home/node/.n8n/config are too wide. This is ignored for now, but in the future n8n will attempt to change the permissions automatically. To automatically enforce correct permissions now set N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true (recommended), or turn this check off set N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=false. {"file":"instance-settings.js","function":"ensureSettingsFilePermissions"}
2026-12-04T17:14:18.086Z | debug | User settings loaded from: /home/node/.n8n/config {"file":"instance-settings.js","function":"loadOrCreate"}
2026-12-04T17:14:18.636Z | debug | Received CLI command {"execPath":"/usr/local/bin/node","scriptPath":"/usr/local/bin/n8n","args":["list:workflow"],"flags":{"onlyId":false},"file":"cli-parser.js","function":"parse"}
2026-12-04T17:14:18.638Z | debug | Registering 0 execution context hooks. {"file":"execution-context-hook-registry.service.js","function":"init"}
2026-12-04T17:14:18.768Z | debug | Lazy-loading nodes and credentials from n8n-nodes-base {"nodes":484,"credentials":389,"file":"lazy-package-directory-loader.js","function":"loadAll"}
2026-12-04T17:14:18.775Z | debug | Lazy-loading nodes and credentials from @n8n/n8n-nodes-langchain {"nodes":112,"credentials":26,"file":"lazy-package-directory-loader.js","function":"loadAll"}
2026-12-04T17:14:18.890Z | debug | Context establishment hooks feature is disabled {"file":"load-nodes-and-credentials.js","function":"injectContextEstablishmentHooks"}
2026-12-04T17:14:18.936Z | debug | Initializing AuthRolesService... {"file":"auth.roles.service.js","function":"init"}
2026-12-04T17:14:18.941Z | debug | No scopes to update. {"file":"auth.roles.service.js","function":"syncScopes"}
2026-12-04T17:14:18.941Z | debug | No obsolete scopes to delete. {"file":"auth.roles.service.js","function":"syncScopes"}
2026-12-04T17:14:18.952Z | debug | No global roles to update. {"file":"auth.roles.service.js","function":"syncRoles"}
2026-12-04T17:14:18.952Z | debug | No project roles to update. {"file":"auth.roles.service.js","function":"syncRoles"}
2026-12-04T17:14:18.952Z | debug | No credential roles to update. {"file":"auth.roles.service.js","function":"syncRoles"}
2026-12-04T17:14:18.953Z | debug | No workflow roles to update. {"file":"auth.roles.service.js","function":"syncRoles"}
2026-12-04T17:14:18.953Z | debug | AuthRolesService initialized successfully. {"file":"auth.roles.service.js","function":"init"}
2026-12-04T17:14:18.975Z | info  | LtTa3jyllqBFfgAF|01 Idempotency Gate (self-hosted 1.x) {"file":"workflow.js"}
```
## n8n log (filtered)
```
2026-12-04T17:14:11.361Z | debug | Starting legacy SQLite execution recovery... {"scopes":["legacy-sqlite-execution-recovery"],"file":"legacy-sqlite-execution-recovery.service.js","function":"cleanupWorkflowExecutions"}
2026-12-04T17:14:11.362Z | debug | Legacy SQLite execution recovery completed. {"scopes":["legacy-sqlite-execution-recovery"],"file":"legacy-sqlite-execution-recovery.service.js","function":"cleanupWorkflowExecutions"}
2026-12-04T17:14:11.902Z | debug | Registered a "clear-test-webhooks" event handler on TestWebhooks#handleClearTestWebhooks {"scopes":["pubsub"],"file":"pubsub.registry.js","function":"init"}
2026-12-04T17:14:11.902Z | debug | Registered a "display-workflow-activation" event handler on ActiveWorkflowManager#handleDisplayWorkflowActivation {"scopes":["pubsub"],"file":"pubsub.registry.js","function":"init"}
2026-12-04T17:14:11.902Z | debug | Registered a "display-workflow-deactivation" event handler on ActiveWorkflowManager#handleDisplayWorkflowDeactivation {"scopes":["pubsub"],"file":"pubsub.registry.js","function":"init"}
2026-12-04T17:14:11.902Z | debug | Registered a "display-workflow-activation-error" event handler on ActiveWorkflowManager#handleDisplayWorkflowActivationError {"scopes":["pubsub"],"file":"pubsub.registry.js","function":"init"}
2026-12-04T17:14:11.902Z | debug | Registered a "add-webhooks-triggers-and-pollers" event handler on ActiveWorkflowManager#handleAddWebhooksTriggersAndPollers {"scopes":["pubsub"],"file":"pubsub.registry.js","function":"init"}
2026-12-04T17:14:11.902Z | debug | Registered a "remove-triggers-and-pollers" event handler on ActiveWorkflowManager#handleRemoveTriggersAndPollers {"scopes":["pubsub"],"file":"pubsub.registry.js","function":"init"}
2026-12-04T17:14:11.920Z | debug | Registered rule: wait-node-subworkflow-v2 {"scopes":["breaking-changes"],"file":"breaking-changes.rule-registry.service.js","function":"register"}
2026-12-04T17:14:11.920Z | debug | Registered rule: cli-activate-all-workflows-v2 {"scopes":["breaking-changes"],"file":"breaking-changes.rule-registry.service.js","function":"register"}
2026-12-04T17:14:11.920Z | debug | Registered rule: workflow-hooks-deprecated-v2 {"scopes":["breaking-changes"],"file":"breaking-changes.rule-registry.service.js","function":"register"}
2026-12-04T17:14:11.941Z | info  | Start Active Workflows: {"scopes":["workflow-activation"],"file":"active-workflow-manager.js","function":"addActiveWorkflows"}
2026-12-04T17:14:12.075Z | debug | Added webhooks for workflow "01 Idempotency Gate (self-hosted 1.x)" (ID LtTa3jyllqBFfgAF) {"scopes":["workflow-activation"],"workflowId":"LtTa3jyllqBFfgAF","file":"active-workflow-manager.js","function":"addWebhooks"}
2026-12-04T17:14:12.080Z | debug | [IsolatedVmBridge] Error handler injected successfully {"file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:12.080Z | info  | Activated workflow "01 Idempotency Gate (self-hosted 1.x)" (ID: LtTa3jyllqBFfgAF) {"scopes":["workflow-activation"],"workflowName":"01 Idempotency Gate (self-hosted 1.x)","workflowId":"LtTa3jyllqBFfgAF","file":"active-workflow-manager.js","function":"activateWorkflow"}
2026-12-04T17:14:12.080Z | debug | Finished activating all workflows {"scopes":["workflow-activation"],"file":"active-workflow-manager.js","function":"addActiveWorkflows"}
2026-12-04T17:14:16.637Z | debug | Received webhook "POST" for path "idem-demo" {"file":"live-webhooks.js","function":"executeWebhook"}
2026-12-04T17:14:16.690Z | debug | Execution added {"executionId":"1","file":"active-executions.js","function":"add"}
2026-12-04T17:14:16.693Z | debug | Execution for workflow 01 Idempotency Gate (self-hosted 1.x) was assigned id 1 {"executionId":"1","file":"workflow-runner.js","function":"runMainProcess"}
2026-12-04T17:14:16.696Z | debug | Execution ID 1 had Execution data. Running with payload. {"executionId":"1","file":"workflow-runner.js","function":"runMainProcess"}
2026-12-04T17:14:16.696Z | debug | Workflow execution started {"workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:16.702Z | debug | Started execution of workflow "01 Idempotency Gate (self-hosted 1.x)" from webhook with execution ID 1 {"executionId":"1","file":"webhook-helpers.js","function":"executeWebhook"}
2026-12-04T17:14:16.718Z | debug | [IsolatedVmBridge] Error handler injected successfully {"file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:16.739Z | debug | [IsolatedVmBridge] Error handler injected successfully {"file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:16.741Z | debug | Start executing node "收到请求 (POST /idem-demo)" {"node":"收到请求 (POST /idem-demo)","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:16.741Z | debug | Running node "收到请求 (POST /idem-demo)" started {"node":"收到请求 (POST /idem-demo)","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:16.741Z | debug | Running node "收到请求 (POST /idem-demo)" finished successfully {"node":"收到请求 (POST /idem-demo)","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:16.742Z | debug | Start executing node "① 生成指纹 + 查重" {"node":"① 生成指纹 + 查重","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:16.742Z | debug | Running node "① 生成指纹 + 查重" started {"node":"① 生成指纹 + 查重","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:16.764Z | debug | Running node "① 生成指纹 + 查重" finished successfully {"node":"① 生成指纹 + 查重","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:16.764Z | debug | Start executing node "② 是否重复?" {"node":"② 是否重复?","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:16.765Z | debug | Running node "② 是否重复?" started {"node":"② 是否重复?","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:16.771Z | debug | Running node "② 是否重复?" finished successfully {"node":"② 是否重复?","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:16.771Z | debug | Start executing node "③ 预占位（writing）" {"node":"③ 预占位（writing）","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:16.771Z | debug | Running node "③ 预占位（writing）" started {"node":"③ 预占位（writing）","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:16.777Z | debug | Running node "③ 预占位（writing）" finished successfully {"node":"③ 预占位（writing）","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:16.778Z | debug | Start executing node "③b 抢占成功?" {"node":"③b 抢占成功?","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:16.778Z | debug | Running node "③b 抢占成功?" started {"node":"③b 抢占成功?","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:16.782Z | debug | Running node "③b 抢占成功?" finished successfully {"node":"③b 抢占成功?","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:16.782Z | debug | Start executing node "④ 写入下游系统（此处为模拟）" {"node":"④ 写入下游系统（此处为模拟）","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:16.782Z | debug | Running node "④ 写入下游系统（此处为模拟）" started {"node":"④ 写入下游系统（此处为模拟）","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:16.787Z | debug | Running node "④ 写入下游系统（此处为模拟）" finished successfully {"node":"④ 写入下游系统（此处为模拟）","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:16.787Z | debug | Start executing node "⑥ 标记完成（done）" {"node":"⑥ 标记完成（done）","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:16.788Z | debug | Running node "⑥ 标记完成（done）" started {"node":"⑥ 标记完成（done）","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:16.792Z | debug | Running node "⑥ 标记完成（done）" finished successfully {"node":"⑥ 标记完成（done）","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:16.792Z | debug | Start executing node "⑦ 返回「已写入」" {"node":"⑦ 返回「已写入」","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:16.793Z | debug | Running node "⑦ 返回「已写入」" started {"node":"⑦ 返回「已写入」","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:16.800Z | debug | Running node "⑦ 返回「已写入」" finished successfully {"node":"⑦ 返回「已写入」","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:16.800Z | debug | Workflow execution finished successfully {"workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:16.802Z | debug | Executing hook (hookFunctionsSave) {"executionId":"1","workflowId":"LtTa3jyllqBFfgAF","file":"execution-lifecycle-hooks.js"}
2026-12-04T17:14:16.818Z | debug | Save execution data to database for execution ID 1 {"executionId":"1","workflowId":"LtTa3jyllqBFfgAF","finished":true,"stoppedAt":"2026-12-04T17:14:16.801Z","file":"shared-hook-functions.js","function":"updateExistingExecution"}
2026-12-04T17:14:16.829Z | debug | Execution response promise cleaned {"executionId":"1","file":"active-executions.js","function":"resolveExecutionResponsePromise"}
2026-12-04T17:14:16.829Z | debug | Execution finalized {"executionId":"1","file":"active-executions.js","function":"finalizeExecution"}
2026-12-04T17:14:16.829Z | debug | Execution removed {"executionId":"1","file":"active-executions.js"}
2026-12-04T17:14:19.112Z | debug | Received webhook "POST" for path "idem-demo" {"file":"live-webhooks.js","function":"executeWebhook"}
2026-12-04T17:14:19.131Z | debug | Execution added {"executionId":"2","file":"active-executions.js","function":"add"}
2026-12-04T17:14:19.132Z | debug | Execution for workflow 01 Idempotency Gate (self-hosted 1.x) was assigned id 2 {"executionId":"2","file":"workflow-runner.js","function":"runMainProcess"}
2026-12-04T17:14:19.134Z | debug | Execution ID 2 had Execution data. Running with payload. {"executionId":"2","file":"workflow-runner.js","function":"runMainProcess"}
2026-12-04T17:14:19.134Z | debug | Workflow execution started {"workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:19.136Z | debug | Started execution of workflow "01 Idempotency Gate (self-hosted 1.x)" from webhook with execution ID 2 {"executionId":"2","file":"webhook-helpers.js","function":"executeWebhook"}
2026-12-04T17:14:19.165Z | debug | [IsolatedVmBridge] Error handler injected successfully {"file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:19.171Z | debug | [IsolatedVmBridge] Error handler injected successfully {"file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:19.172Z | debug | Start executing node "收到请求 (POST /idem-demo)" {"node":"收到请求 (POST /idem-demo)","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:19.172Z | debug | Running node "收到请求 (POST /idem-demo)" started {"node":"收到请求 (POST /idem-demo)","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:19.172Z | debug | Running node "收到请求 (POST /idem-demo)" finished successfully {"node":"收到请求 (POST /idem-demo)","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:19.172Z | debug | Start executing node "① 生成指纹 + 查重" {"node":"① 生成指纹 + 查重","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:19.173Z | debug | Running node "① 生成指纹 + 查重" started {"node":"① 生成指纹 + 查重","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:19.178Z | debug | Running node "① 生成指纹 + 查重" finished successfully {"node":"① 生成指纹 + 查重","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:19.179Z | debug | Start executing node "② 是否重复?" {"node":"② 是否重复?","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:19.179Z | debug | Running node "② 是否重复?" started {"node":"② 是否重复?","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:19.181Z | debug | Running node "② 是否重复?" finished successfully {"node":"② 是否重复?","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:19.182Z | debug | Start executing node "⑤ 返回「已跳过」（重复请求）" {"node":"⑤ 返回「已跳过」（重复请求）","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:19.182Z | debug | Running node "⑤ 返回「已跳过」（重复请求）" started {"node":"⑤ 返回「已跳过」（重复请求）","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:19.188Z | debug | Running node "⑤ 返回「已跳过」（重复请求）" finished successfully {"node":"⑤ 返回「已跳过」（重复请求）","workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:19.188Z | debug | Workflow execution finished successfully {"workflowId":"LtTa3jyllqBFfgAF","file":"logger-proxy.js","function":"exports.debug"}
2026-12-04T17:14:19.188Z | debug | Executing hook (hookFunctionsSave) {"executionId":"2","workflowId":"LtTa3jyllqBFfgAF","file":"execution-lifecycle-hooks.js"}
2026-12-04T17:14:19.191Z | debug | Save execution data to database for execution ID 2 {"executionId":"2","workflowId":"LtTa3jyllqBFfgAF","finished":true,"stoppedAt":"2026-12-04T17:14:19.188Z","file":"shared-hook-functions.js","function":"updateExistingExecution"}
2026-12-04T17:14:19.196Z | debug | Execution response promise cleaned {"executionId":"2","file":"active-executions.js","function":"resolveExecutionResponsePromise"}
2026-12-04T17:14:19.196Z | debug | Execution finalized {"executionId":"2","file":"active-executions.js","function":"finalizeExecution"}
2026-12-04T17:14:19.196Z | debug | Execution removed {"executionId":"2","file":"active-executions.js"}
```
## replay
```
req 1 | http=200 | {"result":"written","key":"02b27cd3b1575139","written_at":"2026-12-04T17:14:19.323Z"}
req 2 | http=200 | {"result":"duplicate_skipped","key":"02b27cd3b1575139","last_status":"done"}
req 3 | http=200 | {"result":"duplicate_skipped","key":"02b27cd3b1575139","last_status":"done"}
req 4 | http=200 | {"result":"duplicate_skipped","key":"02b27cd3b1575139","last_status":"done"}
req 5 | http=200 | {"result":"duplicate_skipped","key":"02b27cd3b1575139","last_status":"done"}
req 6 | http=200 | {"result":"duplicate_skipped","key":"02b27cd3b1575139","last_status":"done"}
req 7 | http=200 | {"result":"duplicate_skipped","key":"02b27cd3b1575139","last_status":"done"}
req 8 | http=200 | {"result":"duplicate_skipped","key":"02b27cd3b1575139","last_status":"done"}
req 9 | http=200 | {"result":"duplicate_skipped","key":"02b27cd3b1575139","last_status":"done"}
req 10 | http=200 | {"result":"duplicate_skipped","key":"02b27cd3b1575139","last_status":"done"}
control | {"result":"written","key":"1103453ae508f9e6","written_at":"2026-12-04T17:14:20.454Z"}
```
## result (written skipped other)
```
1 9 0
```
