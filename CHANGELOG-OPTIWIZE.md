# CHANGELOG

All notable changes to this module will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),  
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Types of changes

`Added` for new features.  
`Changed` for changes in existing functionality.  
`Deprecated` for soon-to-be removed features.  
`Removed` for now removed features.  
`Fixed` for any bug fixes.  
`Security` in case of vulnerabilities.

---
## Version

### [2.71.0] - 2026-03-03

#### Added
- **API Documentation (OpenAPI + Scalar UI)**: Self-hosted API documentation replacing Postman (now paid). All 207 endpoints documented with full request/response schemas, auth levels, and per-endpoint error codes. Accessible at `/api-docs/v1`.
- **Elastic IP `?bind=true` Parameter**: New optional query parameter on `POST /customers/:customerID/elasticIp/add` to immediately assign the IP to the customer (`customer_id` set) instead of just reserving it.
- **Elastic IP `?force=true` Parameter**: New optional query parameter on `DELETE /customers/:customerID/elasticIp/delete/:ipID` to force removal of IPs with cleared ownership fields.
- **Elastic IP SDWAN Safety Check**: Delete endpoint now validates that the IP is not referenced in `sdwan_ip` before allowing removal. This check cannot be bypassed.

#### Changed
- **Elastic IP Add/Delete Restricted to Super-Admin**: Both `add` and `delete` elastic IP endpoints now require super-admin role. Lower roles receive `401 Unauthorized`.
- **Elastic IP Auto-Selection (`reserveFirstFree`)**: Now filters to `/32` subnets only, prioritizes customer-dedicated IPs over the generic pool, and includes IPs reserved for the requesting customer.


### [2.70.0] - 2026-02-24

#### Added
- **Gateway Status Timeline**: New SVG-based timeline chart showing the OK/KO history of each SD-WAN gateway over a configurable time range (5m, 30m, 1h, 6h, 12h, 24h, 48h, 7d). Color-coded segments (green = OK, red = KO, grey = no data) with vertical time grid, "now" indicator, and legend.
- **Crosshair with KO Cause**: Hovering the timeline shows a crosshair with a timestamp tooltip. On KO segments, a red bubble appears indicating the failure cause (PL = Packet Loss, LAT = Latency).
- **Gateway Preference Badges**: Numbered badges next to each gateway name, color-coded by local preference value (110 = orange, 109 = pink, 108 = cyan, 107 = purple). Preference is also shown in the collapse header (`pref=110`).
- **SD-WAN Meta Info Panel**: A summary bar at the top of the SD-WAN details page showing Customer name, Device ID, SD-WAN Contract ID, Description, and Elastic IPs. Data loaded from the SD-WAN config API.
- **Internationalization**: Full EN/IT translations for all new labels (timeline title, time ranges, legend, meta fields).

#### Changed
- **Automator Access Restriction**: Added Traefik IP whitelist middleware to the n8n service. Unauthorized IPs now receive a 403 Forbidden response, preventing fingerprinting and hiding that the Automator is running behind the domain.


### [2.69.0] - 2026-02-17

#### Added
- **Announcements System**: Send banners and toast notifications to your users directly from the dashboard. Supports priorities, categories, time windows, call-to-action buttons, markdown content, and multilingual text (EN/IT). Users can dismiss or acknowledge announcements individually.
- **Elastic IP Reserved Pool**: Subnets assigned to a customer are now permanently reserved. Releasing a subnet from an SD-WAN contract no longer makes it available to other customers — the original customer can reclaim it at any time.
- **Elastic IP Subnet Conflict Check**: Adding a new IP now validates against duplicates and overlapping subnets, preventing accidental conflicts.
- **WebWinbox Upgrade**: Upgraded to noVNC v1.6.0 and Winbox v4.0.1 with two-way clipboard sync, a waiting screen while sessions load, grab-move viewport navigation, and improved rendering quality.
- **WebSSH Rewrite**: Completely rewritten SSH terminal with xterm.js v6.0.0, better scaling across browsers, cleaner UI, and more reliable database connectivity at startup.
- **Device Name Validation**: Device and SD-WAN gateway names now show a character counter and enforce a maximum length of 100 characters.
- **LTE Modem Firmware Upgrade Template**: New template for upgrading LTE modem firmware.

#### Fixed
- Fixed Elastic IP delete confirmation dialog showing an empty field instead of the subnet
- Fixed Elastic IP audit logs recording "SYSTEM" instead of the actual user when detaching from SD-WAN
- Fixed WebWinbox clipboard sync timing and websockify integration
- Fixed announcements reappearing after login when already acknowledged


### [2.68.0] - 2026-02-09
#### Added
- Custom Command: add support for API format (not CLI format)

#### Fixed
- Onboarding of CPE with ROS > 7.x using provisioner


### [2.67.0] - 2026-01-29
#### Fixed
- the check on 3600s in SDWAN Lite


### [2.66.1] - 2026-01-26

#### Fixed
- Refactor onboarding script commands in device controller to use device-mode commands


### [2.66.0] - 2026-01-23

#### Added
- **Device Mass Import**: Added ability to delete all device mass import records
- **Device Mass Import**: Added ability to reset the status of multiple device mass import records
- **Device Mass Import**: Added ability to upload device mass import records with a custom mapping
- **Device Mass Import**: Added ability to download the list of device mass import records

#### Fixed
- **Device Mass Import**: Fixed issue with device mass import when file extension was not case-sensitive


### [2.65.0] - 2026-01-14

#### Changed
- updated automator module

### [2.64.0] - 2025-12-04

#### Fixed
- "ROUTE - Advanced routing failover (netwatch ping) - RouterOS 7" community template now properly handles cleanup when connection switches
- Fixed authentication middleware to fail immediately if API key is invalid, instead of trying JWT token
- SDWAN lite - Enhanced tunnel monitoring with new CPE-side detection algorithm, optimized API check frequency, MTU validation on tunnel recovery, and WireGuard startup support


### [2.63.0] - 2025-12-03

#### Fixed
- Device info update now retrieves all fields (RouterOS, Model, SerialNumber, PublicIP) when connecting via VPN
- License deletion now properly updates the UI in both admin and customer views
- Fixed NULL handling in license count query when customer has no licenses
- Serial number retrieval now uses `system-id` as fallback when `software-id` is empty (improves device identification reliability)

#### Added
- **API Keys System**: New authentication system with API Keys for programmatic access to the platform. Allows super-admin to create long-lived API keys for scripts, automations, and CI/CD integrations. Supports authentication via `X-API-KEY` header or `Authorization: Bearer ctk_live_xxx`. Includes web interface for complete management (create, list, revoke, delete)
- **Device Mass Import**: System for bulk importing devices via CSV file. Supports customer/tenant, primary and secondary IP, SSH credentials. Tracks each record status (todo, unreachable, onboarded, already_onboarded, error). Accessible only to super-admin
- VPN public IP fallback: when API connection to device fails, the public IP from VPN connection is used as fallback
- 5 second delay before attempting API connection after VPN connect (allows VPN to stabilize)

#### Changed
- Enabled every 6 hours cron job for updating active devices info (RouterOS, Model, Serial, PublicIP)
- Improved logging in licence controller using structured logger


### [2.62.0] - 2025-11-10

#### Added
- audit functionality to elastic IP management
- a new button to view and copy the backup .rsc file

### [2.61.0] - 2025-10-15

#### Added
- audit functionality to elastic IP management
- a new button to view and copy the backup .rsc file

### [2.61.0] - 2025-10-15

#### Added
- Monitoring synchronization endpoint for cleaning up orphaned users
- Automatic monitoring cleanup on user/customer deletion or role changes
- Configurable logging system

#### Fixed
- Customer deletion cascade issues
- Orphaned monitoring users cleanup
- cascade delete for customer removing user policy groups, policy groups, policies


### [2.60.0] - 2025-10-14

#### Added
- Zabbix API authentication support for bearer token authentication (needed for zabbix after v.7)

#### Fixed
- to make the onboarding script working after ros 7.21


### [2.59.0] - 2025-10-08

#### Added

- **Dual OVPN IP Management**: Separate tracking of public and private OVPN IP addresses for devices
- **Enhanced Device IP Display**: Unified "IPs" column showing public IP, public OVPN IP, and private OVPN IP
- **Robust OVPN Scripts**: Improved OpenVPN client scripts with retry mechanisms and error handling
- **Database Connection Pool**: Added database connection pool to the API backoffice to prevent abuse

#### Changed

- **OpenVPN Scripts**: Aligned `ovpn-client-up.sh` and `ovpn-client-down.sh` with consistent structure and error handling and updateIp endpoint
- **Database Connection Pool**: Added database connection pool to the API backoffice to prevent abuse
- **Rate Limiting**: Added rate limiting to the `/devices/updateIp` endpoint to prevent abuse
- **Background Device Info Update**: Added background device info update to the `/devices/updateIp` endpoint to prevent abuse


### [2.58.0] - 2025-10-06

#### Added

- log level configuration for api-backoffice
- async method for check all devices availability
- operation method for api-backoffice (max operations, retention time, cleanup interval)
- wimi internal service for get public ip
- optimized device info retrieval with single connection method


### [2.57.0] - 2025-10-06

#### Changed
- possibility of reusing the onboarding string 
- Refactor "add" button components in ListCustomer, ListTenant and ListUser to simplify loading state handling


### [2.56.0] - 2025-09-19

#### Changed

- dialogue management between core component and monitoring
- refactoring of traefik configuration

#### Added
- backup diff feature

#### Fixed
- marketplace requests of coming soon modules
- backup when ROS has changed the date format for ISO compliance in version 7.10


### [2.55.0] - 2025-09-02

#### Modified

- Winbox version updated to 3.42 to ensure compatibility with ROS 7.20
- SDWAN activation template to remain compatible with ROS 7.20

#### Fixed

- Typo in webpanel


### [2.54.0] - 2025-08-04

#### Added

- **pgbouncer** to the services list in docker-compose as bouncer for the postgres database
- multiline for variables on template provisioning


### [2.53.0] - 2025-07-31

#### Added

- active check of IP availability in SDWAN concentrators (if no IP available, the concentrator is not shown in the list)


### [2.52.0] - 2025-07-25

#### Added

- API endpoint to force logout all active users


### [2.51.0] - 2025-07-22

#### Added

- policy&permission management in the webpanel


### [2.50.2] - 2025-07-18

#### Fixed

- fixed sorting of list pages


### [2.50.1] - 2025-07-17

#### Fixed

- fixed order of SDWAN list
- fixed activation of Content Filtering
- fixed backup notification


### [2.50.0] - 2025-07-14

#### Added

- new direct method (without using the OVPN) to manage devices
- new keepDeviceReachable script and scheduler in onboarding process to keep the device reachable

#### Fixed

- fixed sdwan errors no such item (4) and match in mangle from sdwan-loopback interface (and minor bugfixes)


### [2.49.0] - 2025-07-02

#### Fixed

- Content Filtering: fix the issue of the username in the VPN configuration


### [2.48.0] - 2025-06-24

#### Fixed

- Shield: fix the issue of the location name in the DB

#### Changed

- customer search functionality in TopNavbar


### [2.47.0] - 2025-06-17

#### Fixed

- SDWAN onboarding mechanism optimization
- SDWAN Lite onboarding mechanism optimization

#### Added

- SDWAN details status in SDWAN list


### [2.46.0] - 2025-06-05

#### Changed

- sdwan onboarding mechanism


### [2.45.0] - 2025-05-19

#### Changed

- daily_stats: modify the query to manage the sdwan promo range for cloud and on-premise platforms

### [2.44.0] - 2025-04-22

#### Added

- GRAFANA: take the postgres connection params via env. use envsubst to properly configure the provisioned datasource file
- Possibility to super-admin to modify the community template

#### Fixed

- GRAFANA: lock-db managing
- Stylistic fix in SDWAN Lite page
- FlashStart: fix the call to the API to get the list of customers
- links in the footer

#### Changed

- SDWAN provisioning script to handle the activation of a failed gateway (setting 1420 MTU instead of 940)


### [2.43.0] - 2025-03-27

#### Fixed

- the call to troubleshooting when "Shows the devices of all customers"
- removed references to OptiWize in frontend Marketplace
- call to content filtering API to create a new customer


### [2.42.0] - 2025-03-25

#### Changed

- SetDeviceAsOnboarded to fix time
- GetModuleByID of marketplace
- removed references to cloudtik in favor of orchestrator

### [2.41.0] - 2025-03-10

#### Added

- WEBWINBOX: disables windows decor to avoid unrecoverable minimization/closing of the winbox app

### [2.40.0] - 2025-03-04

#### Added

- introduced the visibility for marketplace modueles and a new permission for SDWAN button in device_list

#### Changed

- FTP increment MaxInstances and randomize prepareDevicesBackupWorkerData

### [2.39.0] - 2025-03-03

#### Added

- a fixed version of automator module

#### Changed

- the migrations_check script

### [2.38.0] - 2025-02-28

#### Added

- vars scope of onboarding commands from global to local
- implemented the force delete of a unreacheable device

#### Changed

- SDWAN2.0 allow mono-gateway selection in SDWAN Lite
- Stylistics changes for SDWAN onboarding page
- upgraded golang to 1.22 and go-routeros to v3 WIP due to ROS7.18 compatibility issues

#### Fixed

- orchestrator-sdwan-check-tunX scripts
- Managing of onboarding and access to Mikrotik with ROS7.18

### [2.37.0] - 2025-02-12

#### Added

- DB migrations for sdwan promo

### [2.36.0] - 2025-02-07

#### Added

- DB migrations check method

### [2.35.0] - 2025-01-29

#### Changed

- improved and expanded and published the new MarketPlace

### [2.34.1] - 2025-01-22

#### Fixed

- radius stalls on reject auth

### [2.34.0] - 2025-01-21

#### Added

- OpenVPN Load Balancer modification with triple container setup

### [2.33.0] - 2025-01-21

#### Changed

- Winbox: update to 3.41

### [2.32.0] - 2025-01-10

#### Added

- src_address in ping and traceroute troubleshooting
- Choose server in bandwidth test troubleshooting

### [2.31.0] - 2024-12-18

#### Changed

- manage of MTU in SDWAN

#### Added

- Disclaimer in SDWAN and SDWAN Lite for device with pref-source

### [2.30.0] - 2024-12-12

#### Added

- add SDWAN Lite feature

### [2.29.4] - 2024-12-03

#### Fixed

- move device to another customer (backup and monitoring managementp)

### [2.29.3] - 2024-11-21

#### Changed

- update system to retrive the Public IP of mikrotik

### [2.29.2] - 2024-11-20

#### Fixed

- fix the issue of customer_id field in device list
- SDWAN2.0: fix the issue of noSDWAN orphan routes

### [2.29.1] - 2024-11-18

#### Fixed

- fix the issue of customer_id field in device list

### [2.29.0] - 2024-11-15

#### Added

- possibility to move device to another customer
- possibility for admin to see the device list of a customers

### [2.28.0] - 2024-11-15

#### Added

- last seen in device list
- check device availability in device list before monitoring activation

#### Fixed 

- provisioning with provisioner (removing all default route present)

#### Changed

- SDWAN2.0: update noSDWAN table generation with concentrator IPs

### [2.27.0] - 2024-10-25

#### Changed

- optimization of OVPN up/down scripts

#### Added

- default route control system in the noSDWAN routing table in SDWAN2.0
- Websockify in local for WebWinbox 

### [2.26.0] - 2024-10-23

#### Changed

- SDWAN improvements

### [2.25.0] - 2024-10-23

#### Changed

- Zabbix API authentication parameters due to the new API version (6.2 to 6.4)

### [2.24.0] - 2024-10-22

#### Changed

- Webpanel css and icon optimization

### [2.23.0] - 2024-10-16

#### Fixed

- Removing devices with content filtering active

### [2.22.1] - 2024-10-04

#### Fixed

- SDWAN activation script

### [2.22.0] - 2024-10-03

#### Changed

- grafana alerting

### [2.21.0] - 2024-09-30

#### Added

- SDWAN2.0 maxMTU discovery for wireguard interface

#### Changed

- SDWAN2.0 strengthening the activation script
- SDWAN2.0 improved frontend with clearer logs and improved gateway interface list

### [2.20.0] - 2024-09-20

#### Added

- Content Filtering ProPlus

#### Changed

- Improve the Content Filtering activation script

### [2.19.0] - 2024-09-03

#### Added

- SDWAN2.0 multiIP management
- SDWAN2.0 simplified CPE-side configuration by setting SDWAN as default on the main routing table

### [2.18.0] - 2024-08-19

#### Added

- tenant name in license list
- manage the swtiching of the feature of Forgot Password

### [2.17.0] - 2024-08-13

#### Added

- forget password feature
- advanced search in device list
- internal alert in grafana dashboard

#### Changed

- backup list with device group name

### [2.16.0] - 2024-07-29

#### Added

- migration tempalte to stats ping and interfaces

#### Changed

- GetSDWANDatas filtering ether interfaces
- DB migration for sdwan template

### [2.16.0] - 2024-07-15

#### Added

- new dashboard with updated statistics and graphs
- new stats menù with licenses and stats

#### Changed

- SDWAN template with intelligent PPPoE server
- WebWinbox template

### [2.15.0] - 2024-06-04

#### Added

- Centralized daily_stats

### [2.14.0] - 2024-06-04

#### Changed

- flashStart Activation/Dectivation

### [2.13.0] - 2024-05-23

#### Added

- Granular Permissions & Policies in the webpanel

### [2.12.0] - 2024-05-23

#### Added

- SDWAN statistics status in dashboard

### [2.11.0] - 2024-05-03

#### Changed

- managing of the error in customer, tenant and user frontend
- AddCustomer using sdwan_default_concentrators

### [2.10.0] - 2024-04-19

#### Added

- Implemented local preference in SDWAN
- Wireguard-conf-consistency check with notification

#### Changed

- Fixed provisioning template

### [2.9.1] - 2024-04-18

#### Added

- endpoint check-device-availability to check if a device is available via API

### [2.9.0] - 2024-04-15

#### Added

- OptiWize VPN server IP in environment variables

#### Changed

- User managing in MikroTik devices adding OptiWize address

### [2.8.6] - 2024-04-10

#### Added

- Added addIp and deleteIp endpoints in Elastic IP managing

### [2.8.5] - 2024-04-09

#### Added

- Added the credential managing in Login.vue to pass the login in URL

### [2.8.4] - 2024-04-08

#### Added

- Licences API endpoint
- management_ip in devices endpoint

#### Changed

- Update ListDevices and GetDeviceByID to receive all the needed parameters

### [2.8.3] - 2024-04-06

#### Fixed

- OVPN up script

### [2.8.2] - 2024-03-26

#### Added

- Pacification system to openvpn client configuration

### [2.8.1] - 2024-03-21

#### Fixed

- Tenant/customer and user managing

#### Added

- Separate IMAGE_TAG for every module
- Added DNS_SERVERS env variable to provisioner

### [2.8.0] - 2024-03-12

#### Added

- OpenVPN management feature and migration from L2TP
- api-backoffice: update templates for correct provisioning with OpenVPN

### [2.7.1] - 2024-02-26

#### Added

- Licenses Content Filtering managing

### [2.7.0] - 2024-02-23

#### Added

- Integration with AI-Based Content Filtering by FlashStart in MarketPlace

### [2.6.10] - 2024-02-22

#### Update

- CustomerName and customer choice at user login
- Manage Shield dashboard on new page (no iframe)

#### Fixed

- Search function in list page

### [2.6.9] - 2024-02-19

#### Update

- Provisioner temaplate and webpanel sidebar

### [2.6.8] - 2024-02-19

#### Fixed

- SDWAN small bugs on template (ICMP, blackhole, check frequency)

### [2.6.7] - 2024-02-16

#### Fixed

- Correct Elastic IP Reservation in Web Frontend and fix ListRegions (there were some dulplicated rows)

### [2.6.6] - 2024-02-09

#### Fixed

- Association of SDWAN concentrator with customer

### [2.6.5] - 2024-02-07

#### Fixed

- Fix in onboarding and ssh-winbox template managing all the ip service cases

### [2.6.4] - 2024-02-01

#### Fixed

- The backup management introducing a new remove control

### [2.6.3] - 2024-02-01

#### Changed

- Update template for l2tp dedicated profile and update cleanup script

### [2.6.2] - 2024-02-01

#### Changed

- Update the l2tp profile for managemet

### [2.6.1] - 2024-01-31

#### Changed

- Update the webwinbox docker for production

### [2.6.0] - 2023-12-27

#### Added

- 2FA feature for login
- ElasticIP feature for SDWAN and other services

### [2.5.0] - 2023-12-01

#### Fixed

- Process of delete SDWAM
- Process of creation new customer and association with SDWAN concentrator

### [2.4.0] - 2023-11-21

#### Changed

- Monitoring: new dashboard with update role for user

### [2.3.0] - 2023-11-15

#### Changed

- Control to modify the SDWAN parameter without changing the concentrator

#### Fixed

- the check frequency in SDWAN

### [2.2.0] - 2023-11-12

#### Added

- New feature of console and webwinbox

### [2.1.0] - 2023-10-24

#### Added

- New feature in device list: RouterOS version and Public IP

#### Changed

- Dialog box for admin password

### [2.0.1] - 2023-10-12

#### Added

- invoice API endpoint

#### Fixed

- small bugs

### [2.0.0] - 2023-09-18

#### Added

- SDWAN 2.0: bonding and failover
- Whitelabel
- Managing of user roles (tenant, customer, user)
- Some templates

#### Fixed

- small bugs

### [1.23.0] - 2023-07-03

#### Added

- template for exclude a destination from SDWAN
- the retention of backup in information box

#### Fixed

- error il backup tooltip
- bug on SDWAN visibility in desktop version
- css for device list

#### Changed

- from error to warning in stage 3 of backup log

### [1.22.0] - 2023-06-26

#### Changed

- iframe shield without border

### [1.21.3] - 2023-06-15

#### Fixed

- Shield iFrame SSO managing

### [1.21.2] - 2023-06-14

#### Fixed

- Dockerfile for webpanel

### [1.21.1] - 2023-06-14

#### Fixed

- remove some console.log in frontend

### [1.21.0] - 2023-06-13

#### Added

- integration with Uania Shield service in MarketPlace

#### Fixed

- minor translation bugs

### [1.20.0] - 2023-05-24

#### Added

- popup to notify the password changes
- multilingual Italian and English management
- A>Z ordered variables when using a template in post-provisioning
- dropdown with template search during post-provisioning

#### Fixed

- a bug in adding variables via button in the template

### [1.19.0] - 2023-05-12

#### Added

- Grafana for stats purpose

### [1.18.0] - 2023-03-22

#### Fixed

- troubleshooting bug e crash api-backoffice

### [1.17.0] - 2023-03-20

#### Added

- check on device name
- disclaimer when remove SDWAN

### [1.16.0] - 2023-03-17

#### Changed

- notifications
- backup feature

### [1.15.0] - 2023-03-17

#### Changed

- Backup: notify the manual backup and removing old backup from mikrotik

#### Added

- login: notify a credential error

### [1.14.2 ]- 2023-03-15

#### Fixed

- CheckCustomer
- visibility of system template for user

### [1.14.1] - 2023-03-13

#### Fixed

- query for template adding c.id=0

### [1.14.0] - 2023-03-10

#### Fixed

- monitoring problem when same name

#### Added

- possibility to get backup immidiatly
- community template

### [1.13.0] - 2023-03-06

#### Added

- traefik
- FQDN instead IP

### [1.12.0] - 2023-02-28

#### Added

- provisioning script ICMP firewall rule

### [1.11.0] - 2023-02-27

#### Fixed

- managing multi SDWAN concentrator

### [1.10.0] - 2023-02-14

#### Fixed

- managing of new user for monitoring

### [1.9.0] - 2023-02-14

#### Changed

- end file at the end of provisioning

#### Added

- is_admin feature
- copy&paste button

### [1.8.0] - 2023-02-10

#### Added

- new logo of cloudtik

### [1.7.0] - 2023-02-10

#### Added

- status of SDWAN in device list
- serial in device list

### [1.6.1] - 2023-02-10

#### Fixed

- daily query for stats

### [1.6.0] - 2023-02-08

#### Added

- nightly cron stats

#### Fixed

- check status device
- template are not required

### [1.5.2] - 2023-02-07

#### Changed

- provisioningScript only if exists

### [1.5.1] - 2023-02-07

#### Changed

- removed return when try to remove provisioningScript

### [1.5.0] - 2023-02-06

#### Added

- search in template page (frontend)
- from and To ROS value (frontend)

#### Fixed

- roblem with injection of template

### [1.4.0] - 2023-01-31

#### Added

- Implement multi SDWAN concentrator

### [1.3.2] - 2023-01-26

#### Fixed

- crontab file

### [1.3.1] - 2023-01-26

#### Fixed

- removing console.log

### [1.3.0] - 2023-01-26

#### Changed

- implemented onboard status device

### [1.2.0] - 2023-01-23

#### Changed

- Remove SDWAN from device list

### [1.1.0] - 2023-01-17

#### Changed

- bandwidth test update
- SDWAN with only one gateway
- SDWAN autocomplete naming

### [1.0.0] - 2023-01-06

#### Changed

- Review Of onboarding process (manual and with provisioner) with idempotent script

#### Fixed

- bug of RESET board during onboarding

### [0.31.0] - 2023-01-04

#### Fixed

- Post-provisioning

### [0.30.0] - 2023-01-02

#### Changed

- IP scan and DHCP leases in troubleshooting

### [0.29.0] - 2023-01-02

#### Added

- IP scan and DHCP leases in troubleshooting

### [0.28.0] - 2022-12-30

#### Added

- healthcheck endpoint

### [0.27.0] - 2022-12-29

#### Changed

- provisioner network refactor

### [0.26.0] - 2022-12-29

#### Added

- login/logout and change email

### [0.25.0] - 2022-12-29

#### Added

- multilanguage feature

### [0.24.0] - 2022-12-21

#### Removed

- Delete of device and provisioner

### [0.23.0] - 2022-12-13

#### Added

- Troubleshooting feature

### [0.22.0] - 2022-11-19

#### Added

- Backup feature

### [0.21.0] - 2022-11-14

#### Added

- UpdateProvisionerIPs to have the ID and IP equal in provisioner

### [0.20.0] - 2022-11-14

#### Added

- manage the checking of version out of standard (without Patching - example 7.6)

### [0.19.0] - 2022-11-11

#### Added

- policy of user cloudtik

### [0.18.0] - 2022-11-10

#### Changed

- stylistics change in onboarding commands for device and provisioner

### [0.17.1] - 2022-11-10

#### Added

- device group delete

### [0.17.0] - 2022-11-09

#### Added

- device group
- admin password
- post-provisioning

### [0.16.1] - 2022-10-19

#### Removed

- Console.log

#### Fixed

- bug in route.js for webpanel

### [0.16.0] - 2022-10-19

#### Added

- possibility to change and delete provisiones and devices

#### Changes

- SDWAN settings

### [0.15.0] - 2022-10-19

#### Added

- favicon to webpanel

#### Fixed

- stylistics correction to webpanel

### [0.14.0] - 2022-10-11

#### Fixed

- timezone date

### [0.13.0] - 2022-10-10

#### Added

- bulk provisioning with notifications

### [0.12.0] - 2022-10-07

#### Added

- monitoring feature

### [0.11.1] - 2022-10-05

#### Fixed

- interfaces name in SDWAN

### [0.11.0] - 2022-10-04

#### Removed

- hostnetwork for container

### [0.10.0] - 2022-09-30

#### Changed

- Dashboard improvements

### [0.9.0] - 2022-09-27

#### Added

- DHCP table to assign IP in SDWAN

#### Changed

- lateral menù in webpanel

### [0.8.0] - 2022-09-20

#### Added

- provisioner neighbour devices list
- release RB in template

### [0.7.0] - 2022-09-16

#### Added

- fake datas in real dashboard

### [0.6.0] - 2022-09-16

#### Added

- CloudTik name and log in frontend

### [0.5.0] - 2022-09-16

#### Added

- SDWAN dashboard integration

### [0.4.0] - 2022-09-16

#### Added

- SDWAN auto discovery interfaces

### [0.3.0] - 2022-09-01

#### Added

- API managing for provisioning of devices
- provision of provisioner

### [0.2.0] - 2022-07-01

#### Added

- released the first draft of the main funtional elements

### [0.1.0] - 2022-01-01

#### Added

- first setup of the git projec