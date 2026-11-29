# Incident Management

## 1. Overview

This document records the incident management activities performed during the ServiceNow IT Help Desk and Ticket Management Lab.

The objective is to understand how Help Desk technicians create, investigate, document, update, and resolve IT support incidents using ServiceNow.

## 2. What Is Incident Management?

Incident Management is the process of identifying, recording, investigating, and resolving interruptions or problems affecting IT services.

Help Desk technicians use incident management systems to track customer-reported issues and document the actions taken to restore normal service.

## 3. Incident Creation

A practice incident was created in ServiceNow to simulate a real Help Desk support request.

### Incident Details

| Field | Recorded Information |
|---|---|
| Incident Number | INC0010004 |
| Short Description | User unable to log in to Windows |
| Caller | Selected an existing ServiceNow user |
| Urgency | 2 - Medium |
| State | New |
| Issue Category | Windows login problem |

### Customer-Reported Issue

The user reported being unable to log in to their Windows computer because the password was no longer being accepted.

The following customer-visible comment was entered:

"The user reports that they are unable to log in to their Windows computer. The password is no longer being accepted. IT Support will investigate the issue and provide an update."

## 4. Incident Investigation

The incident was opened for investigation.

The following troubleshooting steps were identified:

1. Confirm the user's username.
2. Check whether Caps Lock is enabled.
3. Verify whether the account is locked.
4. Determine whether a password reset is required.
5. Test the user's login after troubleshooting.

**Note:** These are planned troubleshooting steps for this simulated exercise. They should not be documented as completed actions until actually performed.

## 5. Work Notes vs. Additional Comments

ServiceNow provides separate fields for internal technician documentation and customer communication.

### Work Notes

Work Notes are used by IT support staff to record internal troubleshooting activities.

Examples:

- Checked account lockout status.
- Verified the username with the user.
- Investigated Windows login errors.
- Assisted with an authorized password reset.

### Additional Comments

Additional Comments are used to communicate information directly to the customer.

Examples:

- We are investigating your login issue.
- Please verify that Caps Lock is disabled.
- Your password reset has been completed. Please try logging in again.

## 6. Incident Form Views

The Self Service view and Default view were explored.

The Default view provides access to additional incident fields, including Work Notes.

## 7. Incident Status

The incident was successfully created and opened in ServiceNow.

Current incident status: New

The incident has not yet been resolved.

## 8. Key Findings

- ServiceNow assigns a unique number to each incident.
- The Short Description summarizes the reported issue.
- Urgency helps indicate how quickly an issue needs attention.
- Work Notes document internal technician activities.
- Additional Comments communicate updates to customers.
- Incident records allow technicians to track support requests through resolution.

## 9. Security and Privacy

- Never record customer passwords in incident records.
- Do not publish real customer personal information.
- Sanitize screenshots before uploading them to GitHub.
- Use fictional scenarios for portfolio documentation.
- Only perform password resets through authorized account-management systems.

## 10. Completion Status

**Status:** In Progress

The incident was created and reviewed. Troubleshooting documentation and resolution activities will be recorded as the exercise continues.

## 11. Screenshot Evidence

### ServiceNow Incident Record

The following screenshot demonstrates the creation and review of an incident in ServiceNow.

![ServiceNow Incident Record](../Screenshots/01_servicenow_incident_record.png)

The incident demonstrates:

- Incident ticket creation.
- Incident number assignment.
- Customer-reported issue documentation.
- Urgency and incident state selection.
- Access to technician Work Notes.

- ### Technician Work Notes

The following screenshot demonstrates how internal troubleshooting notes are documented and saved within an existing ServiceNow incident.

![Incident Work Notes](../Screenshots/02_incident_work_notes.png)

The Work Notes demonstrate:

- Internal technician documentation.
- Planned troubleshooting steps.
- Recording investigation progress.
- Saving updates to an existing incident.

### Troubleshooting Progress

The following screenshot demonstrates how a technician documents troubleshooting progress during an ongoing incident.

![Troubleshooting Update](../Screenshots/03_troubleshooting_update.png)

The troubleshooting update demonstrates:

- Verifying the reported username.
- Checking the Caps Lock setting.
- Recording that the login issue continues.
- Identifying the next troubleshooting action.

### Account Lockout Investigation

The following screenshot demonstrates how a technician documents an account lockout finding during a simulated troubleshooting exercise.

![Account Lockout Investigation](../Screenshots/04_account_lockout_investigation.png)

The investigation demonstrates:

- Documenting an account status check.
- Recording a simulated account lockout finding.
- Identifying the appropriate next troubleshooting action.
- Maintaining an internal record of the investigation.

### Login Verification

The following screenshot demonstrates the final login verification stage of the simulated incident troubleshooting process.

![Login Verification](../Screenshots/05_login_verification.png)

The verification demonstrates:

- Documenting the user's login test.
- Recording the simulated successful sign-in.
- Confirming that the reported issue is resolved in the training scenario.
- Maintaining a record of the troubleshooting outcome.

### Incident Resolution

The following screenshot demonstrates the successful resolution of the simulated Windows login incident in ServiceNow.

![Resolved Incident](../Screenshots/06_incident_resolved.png)

The resolution demonstrates:

- Completing the incident troubleshooting workflow.
- Documenting the simulated account recovery.
- Verifying successful user login.
- Providing a customer-facing resolution update.
- Changing the incident state to Resolved.

## 4. Wi-Fi and Internet Connectivity Troubleshooting

### Incident Overview

- **Incident Number:** INC0010005
- **Caller:** System Administrator
- **Short Description:** User unable to access the internet over Wi-Fi
- **Urgency:** 2 - Medium
- **Initial State:** New
- **Status:** In Progress

### Initial Investigation

The user reported that their computer was connected to the Wi-Fi network but could not access the internet.

The initial investigation was documented in the ServiceNow Work Notes.

The troubleshooting process will include:

- Verifying the wireless connection.
- Checking the network configuration.
- Testing network connectivity.
- Identifying the possible cause of the issue.
- Documenting troubleshooting actions and resolution.

### Screenshots

**Initial Wi-Fi Investigation**

![Initial Wi-Fi Investigation](../Screenshots/07_wifi_initial_investigation.png)

*ServiceNow incident showing the initial investigation notes for the Wi-Fi connectivity issue.*

### Wi-Fi Connection Verification

The user confirmed that Wi-Fi was enabled and the computer was connected to the expected wireless network.

The wireless signal appeared strong, but internet access remained unavailable.

This indicates that the wireless connection was established, but additional troubleshooting is required to identify why internet connectivity is unavailable.

**Troubleshooting Result:** Wi-Fi connection verified. Internet access still unavailable.

**Screenshot:**

![Wi-Fi Connection Verification](../Screenshots/08_wifi_connection_verification.png)

*ServiceNow Work Notes documenting the Wi-Fi connection verification.*

### Network Configuration Check

The network configuration was inspected using macOS Terminal with the following command:

`networksetup -getinfo Wi-Fi`

The command displayed the Wi-Fi network configuration, including:

- DHCP configuration.
- IP address assignment.
- Subnet mask.
- Default router.
- IPv6 configuration.

The Mac successfully displayed its network configuration.

**Troubleshooting Result:** The Mac has an assigned IPv4 address and a configured default router. Further testing is required to determine whether the gateway and internet connection are functioning correctly.

**Note:** This command was executed on the MacBook Air used for the lab. The results represent the lab technician's computer, not the simulated user's computer.

**Screenshot:**

![Network Configuration Check](../Screenshots/09_wifi_network_configuration.png)

*macOS Terminal displaying Wi-Fi network configuration information, with identifying network details concealed.*

### Default Gateway Connectivity Test

A connectivity test was performed from the MacBook Air using the macOS Terminal.

The following command was executed:

`ping -c 4 [default-gateway]`

The test returned successful replies from the default gateway.

**Troubleshooting Result:**
- The Mac successfully communicated with the local router.
- The local network connection appears functional.
- Further testing is required to determine whether external internet connectivity and DNS resolution are working correctly.

**Note:** This test was performed on the lab technician's MacBook Air, not the simulated user's computer.

**Screenshot:**

![Default Gateway Connectivity Test](../Screenshots/10_wifi_gateway_connectivity_test.png)

*Successful ping test confirming communication with the local default gateway.*

### External Internet Connectivity Test

An external connectivity test was performed from the MacBook Air using macOS Terminal.

The following command was executed:

`ping -c 4 8.8.8.8`

The test completed successfully.

**Test Results:**
- Packets transmitted: 4
- Packets received: 4
- Packet loss: 0%
- External connectivity: Successful

**Troubleshooting Result:**

The Mac successfully communicated with an external IP address. This confirms that external IP connectivity is working from the lab technician's computer.

Further testing is required to verify DNS resolution.

**Note:** This test was performed on the lab technician's MacBook Air, not the simulated user's computer.

**Screenshot:**

![External Internet Connectivity Test](../Screenshots/11_wifi_external_connectivity_test.png)

*Successful external connectivity test showing zero packet loss.*

### DNS Resolution Test

A DNS resolution test was performed from the MacBook Air using macOS Terminal.

The following command was executed:

`nslookup google.com`

The test successfully resolved the domain name and returned a public IP address.

**Test Results:**
- Domain queried: google.com
- DNS resolution: Successful
- DNS response: Received
- IP address returned: Public Google IP address

**Troubleshooting Result:**

DNS resolution is working correctly on the lab technician's MacBook Air.

The successful gateway, external connectivity, and DNS tests indicate that the Mac's internet connection is functioning normally.

**Note:** These tests were performed on the lab technician's MacBook Air, not the simulated user's computer. They demonstrate the troubleshooting commands and methods used during this exercise.

**Screenshot:**

![DNS Resolution Test](../Screenshots/12_wifi_dns_resolution.png)

*macOS Terminal showing a successful DNS lookup for google.com.*

### Network Connectivity Test Results — ServiceNow Documentation

The results of the network connectivity tests were documented in the Work Notes of incident INC0010005.

The technician recorded the following findings:

- Default gateway connectivity: Successful.
- External internet connectivity: Successful.
- DNS resolution: Successful.

The tests were performed on the IT technician's MacBook Air and confirmed that the technician's network connection was functioning normally.

The affected user's connectivity issue remains under investigation because the technician's test results do not establish the condition of the user's computer.

**Screenshot:**

![Network Connectivity Test Results](../Screenshots/13_wifi_connectivity_test_results.png)

*ServiceNow Work Notes documenting the network connectivity test results.*

### Connectivity Isolation Investigation

The technician began investigating whether the connectivity issue was isolated to the affected computer or involved multiple devices on the same wireless network.

The user was asked to verify whether other devices connected to the same Wi-Fi network could access the internet.

**Investigation Objective:**

- Determine whether the issue affects one device or multiple devices.
- Identify whether the problem may be related to the computer or wireless network.
- Narrow down the possible source of the connectivity issue.

**Investigation Status:** Awaiting the simulated user's response.

**Screenshot:**

![Connectivity Isolation Investigation](../Screenshots/14_wifi_connectivity_isolation.png)

*ServiceNow Work Notes documenting the connectivity isolation investigation.*

### Simulated User Response

For this training scenario, the user reported that other devices connected to the same Wi-Fi network could access the internet successfully.

Only the affected computer was experiencing connectivity problems.

**Troubleshooting Findings:**

- Other devices: Internet access working.
- Affected computer: Internet access unavailable.
- Possible cause: Issue isolated to the affected computer.

**Next Steps:**

Further investigation will focus on the affected computer's network adapter, IP configuration, and DNS settings.

**Investigation Status:** In Progress.

**Screenshot:**

![Simulated User Response](../Screenshots/15_wifi_user_response.png)

*ServiceNow Work Notes documenting the simulated user's response and troubleshooting assessment.*

### Wi-Fi Adapter Investigation

The affected computer's wireless network adapter was checked as part of the simulated troubleshooting exercise.

**Simulated Findings:**

- Wi-Fi adapter: Enabled.
- Adapter status: Operational.
- Wireless connection: Connected.
- Internet access: Still unavailable.

**Troubleshooting Result:**

The wireless adapter appears to be functioning normally, and the computer remains connected to the Wi-Fi network.

The connectivity issue remains unresolved. Further investigation of the affected computer's IP configuration and DNS settings is required.

**Note:** These findings are simulated for training purposes and were not obtained from an actual Windows computer.

**Screenshot:**

![Wi-Fi Adapter Investigation](../Screenshots/16_wifi_adapter_investigation.png)

*ServiceNow Work Notes documenting the simulated Wi-Fi adapter investigation.*

### IP Configuration Investigation

A simulated review of the affected Windows computer's network configuration was performed using the `ipconfig /all` command.

**Simulated Findings:**

- Wi-Fi adapter: Enabled.
- DHCP: Enabled.
- IPv4 address: `169.254.18.42`.
- Subnet mask: `255.255.0.0`.
- Default gateway: Not configured.
- DNS servers: Not configured.

**Troubleshooting Assessment:**

The computer received an APIPA address, indicating that it may not have obtained a valid IP address from the DHCP server.

The missing default gateway and DNS configuration explain why the computer cannot access the internet.

The next step is to attempt to renew the computer's DHCP lease and verify that it receives a valid network configuration.

**Note:** These findings are simulated for training purposes and were not obtained from an actual Windows computer.

**Screenshot:**

![Wi-Fi IP Configuration Investigation](../Screenshots/17_wifi_ip_configuration_check.png)

*ServiceNow Work Notes documenting the simulated Windows IP configuration investigation.*

### Technician MacBook Air DHCP Configuration Check

The technician performed an actual network configuration check on the MacBook Air using macOS Terminal.

**Commands Used:**


### Technician MacBook Air DHCP Renewal Test

The technician performed a DHCP renewal test on the MacBook Air using macOS Terminal.

**Commands Used:**

```bash
sudo ipconfig set en0 DHCP
networksetup -getinfo Wi-Fi
```

These commands request DHCP network configuration for the technician's Wi-Fi interface (`en0`) and display the current Wi-Fi network configuration.

**Initial Observations:**

- DHCP configuration information was displayed.
- IPv6 was set to Automatic.
- The command did not display an IPv4 address, subnet mask, or router address.

**Troubleshooting Assessment:**

The DHCP renewal command was executed successfully without displaying an error. However, the available output does not confirm that the Mac received a valid IPv4 configuration.

Further verification was performed using:

```bash
ipconfig getifaddr en0
```

**Important Note:**

This test was performed on the IT technician's MacBook Air for DHCP troubleshooting practice. It does not renew or repair the simulated Windows user's DHCP lease.

**Screenshot:**

![macOS DHCP Renewal Test](../Screenshots/19_macos_dhcp_renewal_test.png)

---

### Technician MacBook Air IPv4 Verification

Following the DHCP renewal test, the technician verified the IPv4 address assigned to the MacBook Air.

**Command Used:**

```bash
ipconfig getifaddr en0
```

**Observed Result:**

- IPv4 address: Assigned.
- DHCP configuration: IPv4 address available.
- Network interface: en0.

**Troubleshooting Assessment:**

The MacBook Air successfully returned an IPv4 address after the DHCP renewal command.

This confirms that the technician's computer has an assigned IPv4 address.

**Important Note:**

This verification was performed on the IT technician's MacBook Air. It does not confirm that the simulated Windows user's computer has received a valid DHCP lease.

**Screenshot:**

![macOS IPv4 Verification](../Screenshots/20_macos_ipv4_verification.png)

---

### Technician MacBook Air Wi-Fi Interface Verification

The technician inspected the Wi-Fi network interface using macOS Terminal to verify its current operating status and IP configuration.

**Command Used:**

```bash
ifconfig en0
```

**Observed Results:**

- Wi-Fi interface: en0.
- Interface status: Active.
- IPv4 address: Assigned.
- Subnet mask: Configured.
- Broadcast address: Configured.
- IPv6: Configured.

**Troubleshooting Assessment:**

The technician's MacBook Air has an active Wi-Fi interface and a valid IPv4 configuration.

This supports the earlier connectivity tests showing that the technician's computer has working network connectivity.

The inspection confirms that the technician's Wi-Fi interface is operational. It does not establish whether the simulated Windows user's computer has received a valid DHCP lease.

**Important Note:**

This inspection was performed on the IT technician's MacBook Air. The results are separate from the simulated Windows troubleshooting scenario.

**Screenshot:**

![macOS Wi-Fi Interface Configuration](../Screenshots/21_macos_wifi_interface_configuration.png)

---

### DHCP Troubleshooting Assessment — Technician MacBook Air

The technician performed a DHCP renewal test on the MacBook Air's Wi-Fi interface (`en0`) using macOS Terminal.

**Command Used:**

```bash
sudo ipconfig set en0 DHCP
```

The technician then verified the assigned IPv4 address using:

```bash
ipconfig getifaddr en0
```

**Observed Results:**

- IPv4 address: Assigned.
- Wi-Fi interface: en0.
- Interface status: Active.
- Subnet mask: 255.255.255.0.
- DHCP configuration: Available.

**Troubleshooting Assessment:**

The DHCP renewal command was executed on the technician's MacBook Air. Subsequent verification confirmed that the Mac had an assigned IPv4 address and an active Wi-Fi interface.

These results support the earlier network connectivity tests showing that the technician's MacBook Air has working network connectivity.

No changes were made to the router or other network devices.

**Important Note:**

This troubleshooting activity was performed on the technician's actual MacBook Air. It does not represent a DHCP renewal or repair on another computer.

**Screenshot:**

![DHCP Troubleshooting Assessment](../Screenshots/22_dhcp_troubleshooting_assessment.png)

### Final Troubleshooting Assessment

The final troubleshooting assessment for incident INC0010005 was documented in ServiceNow.

The technician verified the DHCP configuration, IPv4 address, and Wi-Fi interface on the MacBook Air.

The simulated investigation identified a DHCP address assignment issue on the affected Windows computer. The simulated troubleshooting outcome was that DHCP address assignment was restored and the computer received a valid network configuration.

**Final Assessment:**
- Technician MacBook Air DHCP configuration: Verified.
- Technician MacBook Air IPv4 configuration: Verified.
- Technician MacBook Air Wi-Fi interface: Verified.
- Simulated Windows DHCP issue: Resolved within the training scenario.

**Note:** The Windows troubleshooting and resolution were simulated. No actual Windows computer was repaired or tested.

**Screenshot:**

![Final Troubleshooting Assessment](../Screenshots/23_wifi_final_troubleshooting_assessment.png)

### Wi-Fi Incident Resolution

Incident INC0010005 was successfully moved to the Resolved state in ServiceNow.

The simulated troubleshooting exercise identified a DHCP address assignment problem affecting the simulated Windows computer.

The simulated issue was documented as corrected, with the computer receiving a valid network configuration.

**Final Incident Details:**

- Incident Number: INC0010005
- Short Description: User unable to access the internet over Wi-Fi
- Resolution Code: Solution provided
- State: Resolved
- Customer-facing resolution update: Submitted
- Resolution Notes: Documented

**Final Troubleshooting Outcome:**

- Wi-Fi connection investigation: Completed.
- Network connectivity testing: Completed.
- DHCP troubleshooting: Completed.
- IPv4 verification: Completed.
- Wi-Fi interface verification: Completed.
- Simulated DHCP issue: Resolved.

**Training Note:** The affected Windows computer's DHCP issue and its correction were simulated. The actual DHCP renewal and network verification were performed on the technician's MacBook Air.

**Screenshot:**

![Wi-Fi Incident Resolved](../Screenshots/24_wifi_incident_resolved.png)

## Overall Incident Management Status

| Incident | Description | Status |
|---|---|---|
| INC0010004 | Windows login problem | Resolved |
| INC0010005 | Wi-Fi and internet connectivity problem | Resolved |

Both practice incidents have been documented and moved to the Resolved state in ServiceNow.

The exercises demonstrate incident creation, investigation, technician Work Notes, customer-facing comments, troubleshooting documentation, and incident resolution.
