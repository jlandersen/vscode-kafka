# Change Log
All notable changes to `Tools for Apache Kafka®` are documented in this file.

## [Unreleased]

### Fixed
- Updated transitive dependencies to address security vulnerabilities in `fast-uri`, `browserslist`, and `qs`.
- Updated `glob`, `node-forge`, `serialize-javascript`, `cross-spawn`, `@azure/identity`, `@azure/msal-node`, and `terser` to address security vulnerabilities.

## [0.31.0] - 2026-08-15

### Changed
- Upgraded `@platformatic/kafka` to 2.x, bringing consumer group and offset handling fixes (incremental fetch session reuse, `OFFSET_OUT_OF_RANGE` recovery, stale metadata during group rejoin, bootstrap broker failover) and Xerial Snappy decoding support.
- The default consumer `maxBytes` is now 50 MB (previously 10 MB) when not explicitly configured, following the upgraded Kafka client default.

### Removed
- Minimum required VS Code version is now 1.110.0, as the upgraded Kafka client requires Node.js 22.22.0 or later.

## [0.30.5] - 2026-06-28

### Changed
- Servicing release with dependency updates only.

## [0.30.4] - 2026-06-07

### Changed
- Servicing release with dependency updates only.

## [0.30.3] - 2026-05-26

### Changed
- Servicing release with dependency updates only.

## [0.30.2] - 2026-05-10

### Changed
- Servicing release with dependency updates only.

## [0.30.1] - 2026-04-18

### Fixed
- Hardened webview CSP handling for the consumer viewer, consumer group offset editor, and embedded documentation links.
- Consumer message viewer now opens in the active editor column instead of beside it, working around a VS Code regression where webviews opened in a freshly-created split column did not render until the tab was switched.

## [0.30.0] - 2026-04-18

### Added
- **Consumer Group Offset Editing**: Added an `Edit Consumer Group Offsets` command in the Kafka explorer so committed offsets can be reviewed and updated from a dedicated webview with per-partition start/end offsets, lag, validation, and bulk fill actions for earliest/latest values. (@radaru)

### Changed
- Numerous dependency updates.

## [0.29.0] - 2026-04-03

### Added
- **TLS SNI Setting**: Added a `serverName` SSL setting so cluster connections can opt in to sending the current broker hostname during the TLS handshake. (@radaru)

### Changed
- Numerous dependency updates.

## [0.28.1] - 2026-03-20

### Fixed
- Fix SASL and SSL connections failing after 0.28.0 migration. The default cluster provider was not passing authentication and TLS settings to the Kafka client. [#258](https://github.com/jlandersen/vscode-kafka/issues/258)
- Fixed the `sasl-plain` test cluster so Kafka starts correctly without trying to use the broker JAAS file for ZooKeeper SASL.

## [0.28.0] - 2026-03-14

### Changed
- **Kafka Client Migration**: Migrated from kafkajs to @platformatic/kafka. The extension now ships platform-specific builds (e.g. darwin-arm64, linux-x64) instead of a single universal package.
- **Release Pipeline**: Release workflow now builds target-specific VSIX artifacts, validates installability in CI, and publishes Marketplace/Open VSX from those prebuilt packages.
- General performance improvement of Kafka operations.

## [0.27.0] - 2026-03-01

### Added
- **Schema Registry Integration**: Added first-class Schema Registry support with reusable registry connections, cluster linking, and explorer browsing for subjects and schema versions.

## [0.26.0] - 2026-02-28

### Added
- Add new consumer Message Viewer UI with search, filters, histogram, and export support.

## [0.25.1] - 2026-02-27

### Fixed
- Validate LZ4 block checksums instead of silently skipping them.
- Reject LZ4 block-dependent (linked) frames instead of silently producing corrupt output.

## [0.25.0] - 2026-02-26

### Added
- **LZ4 Compression Support**: Added LZ4 compression codec so that topics using LZ4 compression can be produced to and consumed from. Uses a built-in pure JavaScript implementation with no external dependencies. See [#254](https://github.com/jlandersen/vscode-kafka/issues/254).

## [0.24.0] - 2026-02-16
### Added
- **Protobuf Value Format for Producer/Consumer Blocks**: Added `value-format: protobuf(fully.qualified.Message)` with `value-schema` as `.proto` `file(...)` support for `.kafka` producer and consumer blocks, including protobuf serialization/deserialization and schema-aware diagnostics. See [#236](https://github.com/jlandersen/vscode-kafka/issues/236).

### Changed
- **BREAKING**: Updated `@faker-js/faker` to v10.
- **BREAKING**: Minimum supported VS Code version is now `1.101.0` (support for older versions has been dropped).

## [0.23.0] - 2026-02-14

### Added
- **Avro Value Format for Producer/Consumer Blocks**: Added `value-format: avro` for `.kafka` producer and consumer blocks with `value-schema` support for inline/file schemas, schema-aware validation diagnostics, and Avro serialization/deserialization when producing and consuming messages. See [#114](https://github.com/jlandersen/vscode-kafka/issues/114).

## [0.22.0] - 2026-02-14

### Added
- **JAAS Config Wizard Input**: Added a JAAS config input field in the cluster wizard with live parsing that auto-selects SASL mechanism and fills existing PLAIN/SCRAM/OAUTHBEARER fields. See [#8](https://github.com/jlandersen/vscode-kafka/issues/8).
- **Bulk Topic Deletion**: Added support for deleting multiple topics in one action from the Explorer and from the `Delete Topic` command. See [#107](https://github.com/jlandersen/vscode-kafka/issues/107).
- **JKS Truststore Support**: Added support for configuring SSL truststores in JKS format with a truststore password, converting certificates to KafkaJS TLS CA settings. See [#216](https://github.com/jlandersen/vscode-kafka/issues/216).
- **Kafka File Topic Creation Quick Fix**: Added a quick fix for `Unknown topic` diagnostics in `.kafka` files that opens the create-topic wizard with the topic name prefilled. See [#168](https://github.com/jlandersen/vscode-kafka/issues/168).
- **FakerJS Quick Fixes in .kafka Files**: Added code actions for FakerJS syntax and model errors, including missing braces, unexpected tokens, and invalid module/method names. See [#167](https://github.com/jlandersen/vscode-kafka/issues/167).
- **JSON Value Format for Producer Blocks**: Added `value-format: json` for `.kafka` producer blocks with JSON body validation diagnostics and completion support. See [#229](https://github.com/jlandersen/vscode-kafka/issues/229).
- **JSON Schema Validation for Producer Blocks**: Added `value-schema` for `.kafka` producer blocks to validate `value-format: json` payloads against inline JSON Schema or `file(...)` schema references. See [#229](https://github.com/jlandersen/vscode-kafka/issues/229).

### Fixed
- **Cluster Connection Status in Explorer**: Hide cluster children when disconnected, show a connected icon when online, and show a failure icon with hover details when connection fails. See [#22](https://github.com/jlandersen/vscode-kafka/issues/22).

## [0.21.0] - 2026-02-13

### Added
- **Produce Records Input**: Added "Produce records..." code lens action that opens an input box to specify a custom number of records to produce. See [#95](https://github.com/jlandersen/vscode-kafka/issues/95).
- **Kafka File Quick Fixes**: Added code actions to insert missing `topic:` properties and missing `:` assigners in .kafka files. See [#169](https://github.com/jlandersen/vscode-kafka/issues/169).
- **Explorer UX**: Show empty-state and error items in the Kafka explorer tree for topics, brokers, consumer groups, and configs.

### Fixed
- **Error Messaging Consistency**: Unified command error handling to use shared KafkaJS-aware error formatting.
- **OAuth Token Fetch Resilience**: Added timeout and retry behavior for OAUTHBEARER token requests.
- **Edit Cluster Validation**: Allow saving edits without triggering a duplicate name error when the name is unchanged.

### Changed
- Updated Node.js from 18 to 22 for CI and development.

## [0.20.0] - 2026-02-07
### Fixed
- **Cluster Selection in .kafka Files**: Fixed issue where selecting a cluster in .kafka files would not work. The fix addresses two problems: VS Code's configuration API returning unexpected object structures instead of arrays when reading cluster settings, and cluster selection not working when no workspace folder is open (now uses in-memory storage as fallback).
- **Custom Helper Diagnostics**: Fixed false syntax error "Missing '.' after '$timestamp'" for custom template helpers like `{{$timestamp}}`, `{{$date.now}}`, `{{$date.iso}}`, and `{{$date.unix}}`.

### Added
- **Folding Support for .kafka Files**: Added AST-based folding support for PRODUCER and CONSUMER blocks in .kafka files. This replaces the TextMate-based folding which failed when CONSUMER blocks didn't end with `###`. See [#179](https://github.com/jlandersen/vscode-kafka/issues/179).
- **Snappy Compression Support**: Added support for consuming and producing messages with Snappy compression. See [#217](https://github.com/jlandersen/vscode-kafka/issues/217).

## [0.19.1] - 2026-02-04
### Fixed
- Fixed critical issue preventing users from adding new clusters through the cluster configuration wizard. See [#248](https://github.com/jlandersen/vscode-kafka/issues/248).

### Added
- **SSL/TLS Passphrase Support**: Added support for using passphrase-protected (encrypted) private keys for mTLS authentication. You can now specify a passphrase in the cluster configuration wizard when using encrypted SSL private keys. See [#191](https://github.com/jlandersen/vscode-kafka/issues/191).

### Changed
- **Cluster Storage in Settings**: Cluster configurations are now stored in VS Code settings.json (machine scope) instead of workspace state. Existing clusters are automatically migrated on first activation. See [#90](https://github.com/jlandersen/vscode-kafka/issues/90).

## [0.19.0] - 2026-02-01
### Added
- **SASL/OAUTHBEARER Authentication**: Added support for OAuth 2.0 authentication using the OAUTHBEARER mechanism. See [#27](https://github.com/jlandersen/vscode-kafka/issues/27).
- **AWS MSK IAM Authentication**: Added support for connecting to AWS MSK clusters using IAM authentication. Supports temporary credentials with session tokens. See [#249](https://github.com/jlandersen/vscode-kafka/issues/249).
- **Consumer Table View**: Added ability to view consumed Kafka messages in an Excel-like table format. Click the "View as Table" button in the consumer editor to open a table view with columns for Key, Partition, Offset, Value, and Headers. See [#109](https://github.com/jlandersen/vscode-kafka/issues/109).
- **Scheduled Message Production**: Added support for producing messages at regular intervals using the `every` property in .kafka files. Supports time units: `s` (seconds), `m` (minutes), `h` (hours). Example: `every: 3s`. See [#127](https://github.com/jlandersen/vscode-kafka/issues/127).
- **SSL Hostname Verification Control**: Added ability to disable SSL certificate hostname verification in cluster configuration. This is useful for development environments with self-signed certificates or hostname mismatches. Should only be used in development environments. See [#224](https://github.com/jlandersen/vscode-kafka/issues/224).
- **Delete Topic Records**: Added ability to delete all records from a topic (empty topic) via the "Delete Records" context menu option. This operation deletes all messages from all partitions of the selected topic. See [#31](https://github.com/jlandersen/vscode-kafka/issues/31).

### Development
- Added integration test infrastructure using Testcontainers for automated testing with real Kafka clusters.
- Reorganized test clusters into dedicated `test-clusters/` directory with helper scripts for manual testing.

## [0.18.0] - 2026-02-01
### Added
- **Secure Credential Storage**: Cluster passwords are now stored securely using VS Code's SecretStorage API instead of plain text. Passwords are encrypted and stored in the operating system's keychain (macOS Keychain, Windows Credential Manager, Linux Secret Service). See [#174](https://github.com/jlandersen/vscode-kafka/issues/174).
  - Existing passwords are automatically migrated to secure storage on first activation.
  - Fallback support for environments without SecretStorage API (e.g., Eclipse Theia).
- **Custom Date/Time Template Helpers**: Added custom template helpers for .kafka files: `{{$timestamp}}`, `{{$date.now}}`, `{{$date.iso}}`, `{{$date.unix}}`. See [#242](https://github.com/jlandersen/vscode-kafka/issues/242).

### Changed
- Cluster settings storage model: SASL passwords are now stored separately from cluster metadata for enhanced security.

### Fixed
- Fixed cluster wizard title to display "New Cluster" or "Edit Cluster - [name]" for better context. See [#204](https://github.com/jlandersen/vscode-kafka/issues/204).
- Fixed consumer count not being reset in status bar when deleting a cluster. Consumers are now properly closed when their cluster is deleted. See [#75](https://github.com/jlandersen/vscode-kafka/issues/75).
- Deleting a consumer group now automatically stops all active consumers using that group. See [#110](https://github.com/jlandersen/vscode-kafka/issues/110).
- **Improved Error Messages**: Error messages now include detailed context from KafkaJS errors. See [#108](https://github.com/jlandersen/vscode-kafka/issues/108).
  - Consumer group deletion errors now show group ID, error codes, and consumer state (e.g., "Group 'my-group': The consumer group is not empty (error code: 26)")
  - Protocol errors include error type and code information
  - Connection errors display broker addresses
  - Request timeout errors show timing details and correlation IDs
  - Generic KafkaJS errors include retry information, causes, and help URLs when available

## [0.17.0] - 2026-01-11
### Changed
- This is a servicing release to address security vulnerabilities in dependencies.
- **BREAKING**: Minimum VS Code version is now 1.75.0 (was 1.37.0).
- **BREAKING**: Migrated from abandoned `faker` package to `@faker-js/faker`. Template syntax has changed:
  - `name.*` → `person.*` (e.g., `{{name.firstName}}` → `{{person.firstName}}`)
  - `address.*` → `location.*` (e.g., `{{address.city}}` → `{{location.city}}`)
  - `random.uuid` → `string.uuid`
  - `random.number` → `number.int`
  - `random.float` → `number.float`
  - `phone.phoneNumber` → `phone.number`
  - `company.companyName` → `company.name`
  - See [@faker-js/faker migration guide](https://fakerjs.dev/guide/upgrading.html) for full details.
- Updated all dependencies to latest versions for security and compatibility.
- Updated CI to use Node.js 18.x (was 12.x).
- Updated GitHub Actions to latest versions.
- Simplified activationEvents (VS Code 1.74+ auto-generates most events).
- Removed deprecated locale codes and added new ones for faker.js.

### Fixed
- Security vulnerabilities in json5, qs, loader-utils, and terser dependencies.
- Typo in activationEvents (`vscode-kafa` → `vscode-kafka`).
- Fixed "invalid tree item" error when viewing broker/topic configs with null values.
- Fixed icon paths to use proper VS Code Uri format for tree items.

### Development
- Updated TypeScript to 5.x.
- Updated ESLint to 8.x.
- Migrated from `vscode-test` to `@vscode/test-electron`.
- Migrated from `vsce` to `@vscode/vsce`.
- Updated glob to 10.x with new async API.

## [0.16.0] - 2022-06-28
### Added
- Added consumers filter. See [#226](https://github.com/jlandersen/vscode-kafka/pull/226).

## [0.15.0] - 2022-06-28
### Added
- Added offset nodes to Consumer Group nodes. See [#225](https://github.com/jlandersen/vscode-kafka/pull/225).
- Added inline command activation to Produce Record / Start Consumer. See [Doc](https://github.com/jlandersen/vscode-kafka/blob/master/docs/KafkaFile.md#inline-activation), [#220](https://github.com/jlandersen/vscode-kafka/issues/220).

### Changed
- Updated KafkaJS to 2.0.1 . See [#223](https://github.com/jlandersen/vscode-kafka/pull/223).

## [0.14.0] - 2021-11-17
### Added
- Send and print headers of message. See [#209](https://github.com/jlandersen/vscode-kafka/pull/209)

### Changed
- Cluster Wizard fails loading assets ERR_ABORTED 404. See [#211](https://github.com/jlandersen/vscode-kafka/issues/211).

## [0.13.0] - 2021-07-27
### Added
- Show cluster state in kafka file. See [#175](https://github.com/jlandersen/vscode-kafka/pull/175).
- Validation for available topics in `.kafka` files. See [#153](https://github.com/jlandersen/vscode-kafka/issues/153).
- Hover support in `.kafka` files. See [#149](https://github.com/jlandersen/vscode-kafka/issues/149).
- String encoding serialization support. See [#181](https://github.com/jlandersen/vscode-kafka/issues/181).
- Refresh Cluster Provider API when extensions are installed/uninstalled. See [#137](https://github.com/jlandersen/vscode-kafka/issues/137).
- Edit cluster configuration. See [#25](https://github.com/jlandersen/vscode-kafka/issues/25).
- Added SSL configuration. See [#86](https://github.com/jlandersen/vscode-kafka/issues/86).
- `Select Cluster` command provides the option to create a new cluster. See [#103](https://github.com/jlandersen/vscode-kafka/issues/103).
- Expose new internal commands (`vscode-kafka.api.saveclusters` and `vscode-kafka.api.deleteclusters`) to programmatically add/delete clusters (from 3rd party extensions). See [#182](https://github.com/jlandersen/vscode-kafka/issues/182).

### Changed
- Changed cluster wizard to use a Webview. See [#88](https://github.com/jlandersen/vscode-kafka/issues/88).
- Hide internal [strimzi](https://strimzi.io/) topics/consumers by default. See [#176](https://github.com/jlandersen/vscode-kafka/pull/176).
- Simplify snippets. See [#180](https://github.com/jlandersen/vscode-kafka/pull/180).
- Allow non-SSL configuration with SASL authentication. See [#200](https://github.com/jlandersen/vscode-kafka/issues/200).

## [0.12.0] - 2021-04-26
### Added
- Extension API to contribute clusters. See [#123](https://github.com/jlandersen/vscode-kafka/issues/123) and [#160](https://github.com/jlandersen/vscode-kafka/pull/160).
- New `Discover Cluster Providers` command to search for extensions contributing cluster providers. See [#165](https://github.com/jlandersen/vscode-kafka/pull/165).
- Declare key/value formats for CONSUMER in kafka file. See [#112](https://github.com/jlandersen/vscode-kafka/issues/112).
- Declare key/value formats for PRODUCER in kafka file. See [#113](https://github.com/jlandersen/vscode-kafka/issues/113).
- Completion support for property names and values of CONSUMER and PRODUCER blocks. See [#146](https://github.com/jlandersen/vscode-kafka/issues/146).
- Completion support for FakerJS PRODUCER key and value. See [#152](https://github.com/jlandersen/vscode-kafka/issues/152).
- Completion support for available topics for CONSUMER and PRODUCER blocks. See [#150](https://github.com/jlandersen/vscode-kafka/issues/150).
- Validation support for property names and values of CONSUMER and PRODUCER blocks. See [#152](https://github.com/jlandersen/vscode-kafka/issues/152).
- Validation support for FakerJS PRODUCER key and value. See [#154](https://github.com/jlandersen/vscode-kafka/issues/154).

### Changed
- Renamed extension as `Tools for Apache Kafka®`
- Improved the "New topic" wizard: the replication factor is now read from the broker configuration. Input will be skipped if value can't be higher than 1. See [#64](https://github.com/jlandersen/vscode-kafka/issues/64).
- The "Kafka Producer Log" output view is no longer shown automatically when producing messages. See [#134](https://github.com/jlandersen/vscode-kafka/issues/134).
- A progress notification is displayed when producing messages. See [#117](https://github.com/jlandersen/vscode-kafka/issues/117).
- Fix bad highlighting when declaring json messages with fakerjs placeholders. See [#132](https://github.com/jlandersen/vscode-kafka/issues/132).
- Fix .kafka comments which breaks syntax coloration in producers and consumers. See [#161](https://github.com/jlandersen/vscode-kafka/issues/161).
- Fix .kafka comments snippet to insert `--` instead of `---`. See [#163](https://github.com/jlandersen/vscode-kafka/pull/163).
- Use kafka clients pooling for starting consumer. See [#138](https://github.com/jlandersen/vscode-kafka/issues/138).

## [0.11.0] - 2021-03-08
### Added
- Newly created topic or cluster is automatically selected in the Kafka Explorer. See [#61](https://github.com/jlandersen/vscode-kafka/issues/61).
- Click on empty Kafka explorer to add a new cluster. See [#87](https//github.com/jlandersen/vscode-kafka/pull/87).
- Added glob patterns to filter topics (`kafka.explorer.topics.filters`) and consumer groups (`kafka.explorer.consumers.filters`) out of the Kafka explorer. See [#74](https://github.com/jlandersen/vscode-kafka/pull/74).
- Kafka Explorer item labels can now be copied to the clipboard (supports multi selection). See [#68](https://github.com/jlandersen/vscode-kafka/issues/68).
- Selected Cluster or Topic can now be deleted via the Delete shortcut (Cmd+Backspace on Mac). See [#79](https://github.com/jlandersen/vscode-kafka/issues/79)
- Added SASL/SCRAM-256 and SASL/SCRAM-512 authentication support. See [#3](https://github.com/jlandersen/vscode-kafka/issues/3).
- Added the option to enable basic SSL support for clusters without authentication. See [#84](https://github.com/jlandersen/vscode-kafka/issues/84).
- The consumer view now provides a `Clear Consumer View` command. See [#84](https://github.com/jlandersen/vscode-kafka/issues/40).
- Added support for consumer group deletion. See [#26](https://github.com/jlandersen/vscode-kafka/issues/26).
- .kafka files can define a `CONSUMER` block, to start a consumer group with a given offset, partitions. See [#96](https://github.com/jlandersen/vscode-kafka/issues/96).
- .kafka files show the selected cluster as a codelens on the first line. See [#102](https://github.com/jlandersen/vscode-kafka/issues/102).

### Changed
- Improved the "New cluster" and "New topic" wizards: now include validation and a back button. See [#21](https://github.com/jlandersen/vscode-kafka/issues/21).
- Newly created topic or cluster is automatically selected in the Kafka Explorer. See [#61](https://github.com/jlandersen/vscode-kafka/issues/61).
- Internal topics are now hidden by default. See [#29](https://github.com/jlandersen/vscode-kafka/issues/29) and [#74](https://github.com/jlandersen/vscode-kafka/pull/74).
- Elements are now sorted alphabetically in the Kafka explorer. See [#63](https://github.com/jlandersen/vscode-kafka/issues/63).
- Clusters are now sorted in the cluster selection wizard. See [#83](https://github.com/jlandersen/vscode-kafka/issues/83).
- Currently selected cluster is now visible in the explorer and the `Select Cluster` menu is displayed only for unselected clusters. See [#82](https://github.com/jlandersen/vscode-kafka/issues/82).
- Message keys can now be randomized in *.kafka producer files. See [#66](https://github.com/jlandersen/vscode-kafka/issues/66).

## [0.10.0] - 2021-01-02
### Added
- Added confirmation before deleting a cluster.
- Added support for topic deletion. Right-click on a topic and select `Delete Topic`. Be aware that, depending on the cluster configuration (`auto.create.topics.enable:true`), deleted topics *might* be recreated automatically after a few moments.
- Added support for randomized record templates, in *.kafka producer files. Simply inject mustache-like placeholders of [kafka.js properties](https://github.com/Marak/faker.js#api-methods), like ``{{name.lastName}}`` or ``{{random.number}}``. Some randomized properties can be localized via the `kafka.producers.fakerjs.locale` setting.
- Added *.kafka producer snippets
- Added [instructions](https://github.com/jlandersen/vscode-kafka#ci-builds) to manually install CI builds.
- Syntax coloration for Kafka consumer view.

### Changed
- Fixed Kafka cluster wizard, no longer disappears when losing focus.
- Moved the underlying Kafka library to KafkaJS (https://kafka.js.org/) (brings a heap of benefits such as larger API surface, less dependencies and is generally more maintained).
- Refresh Kafka Explorer when producing messages, so new topics can be discovered automatically.
- Refresh Kafka Explorer when starting a consumer.
- Automatically select cluster when there's only one available.
- Starting an already started consumer no longer displays an error, opens corresponding view instead
- Fixed restarting a stopped consumer would not display the `Consumer started` message until the next message was consumed.
- Minimize the chances of opening duplicate consumer views.

## [0.9.0] - 2020-05-30
### Added
 - Support for registering multiple clusters is here! As a result, some of the the VS Code settings are now gone (kafka host, username and password) and any cluster should be added from the explorer.
 For some actions (such as producing records) a specific cluster must be selected either via the explorer or the command palette.

### Changed
 - No longer shows connection status on specific brokers (the extension will move to Kafka.js in the future, which doesen't expose this status + it didn't serve any useful need).

## [0.8.3] - 2020-05-01
### Changed
 - Use webpack bundling for extension distribution.
 - Bump dependencies

## [0.8.2] - 2019-12-23
### Changed
 - Fix initial offset not being used for new consumer groups (https://github.com/jlandersen/vscode-kafka/issues/6).

## [0.8.1] - 2019-11-12
### Changed
 - Fix installations not always getting required dependencies installed.

## [0.8.0] - 2019-11-10
### Changed
 - Updated dependencies for latest kafka-node changes. This brings in an upstream fix to configs for clusters with more than 1 broker, which previously failed (https://github.com/jlandersen/vscode-kafka/issues/7).

## [0.7.2] - 2019-06-02
### Changed
 - Updated dependencies for latest kafka-node changes
 - Force SSL when using SASL/PLAIN authentication for consumers as well (same as 0.7.1)

## [0.7.1] - 2019-05-28
### Changed
 - Force SSL when using SASL/PLAIN authentication (thanks @joanrieu)

## [0.7.0] - 2019-04-12
### Added
 - New configuration for sorting topics (defaults to name)
 - Dump metadata about topics or broke/cluster to YAML by right clicking the resource in explorer (or via command menu)
 - Connecting using SASL/PLAIN authentication is now possible

### Changed
 - Bumped kafka-node to 4.1.x

## [0.6.0] - 2019-03-05
### Added
- Consuming is now possible! Activate either by right clicking a topic in the explorer or from the command palette. Make sure to read the [README](https://github.com/jlandersen/vscode-kafka) for details.

### Changed
 - Some refactorings that improves things behind the scenes here and there

 ### Known issues
 - Expanding configs for brokers in clusters of more than one broker results in an error. Pending fix in kafka-node ([issue](https://github.com/SOHU-Co/kafka-node/issues/1172)).

## [0.5.2] - 2019-02-01
### Changed
- Update to latest kafka-node package which fixes an issue when controller id is 0

## [0.5.1] - 2019-01-30
### Changed
- Fix handling when unable to connect to cluster
- Fix syntax for topic in kafka file when topic name includes number, dot or underscore

## [0.5.0] - 2019-01-21
### Added
- Producing is now possible using the "Kafka" language mode (.kafka files)

### Changed
- Show info message instead of error when no host is configured for certain actions (.g. create topic)

## [0.4.0] - 2019-01-12
### Added
- New consumer group view in explorer
- Configuration entries now available for brokers and topics

### Changed
- Show broker id for brokers in addition to host

## [0.3.0] - 2019-01-09
### Added
- Add create topic action

### Changed
 - Show additional topic partition information in explorer (leader and ISR status)

## [0.2.0] - 2019-01-03
### Added
- Add partition and replica count for topics
- Add port and controller indicator for brokers

## [0.1.0] - 2018-12-31
### Changed
- Fix loading hosts setting on startup

## [0.0.1] - 2018-12-30
- Initial release
