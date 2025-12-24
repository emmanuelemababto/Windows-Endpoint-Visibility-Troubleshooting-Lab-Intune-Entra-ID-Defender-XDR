# Windows-Endpoint-Visibility-Troubleshooting-Lab-Intune-Entra-ID-Defender-XDR

This lab demonstrates a hands-on Windows endpoint enrollment and onboarding scenario using Microsoft Intune, Microsoft Entra ID, and Microsoft Defender for Endpoint

LAB PURPOSE

The purpose of this lab was to create an administrative user, onboard a Windows device into Microsoft Defender for Endpoint, and verify that the device appeared in Microsoft Intune for centralized management. During the process, the device failed to appear in Intune, requiring troubleshooting and remediation.

This lab documents the exact steps taken, the issue encountered, and how it was resolved.

LAB TASK ASSIGNED

I was asked to complete the following tasks:

• Create a user with administrative privileges
• Enroll a Windows device into Microsoft Entra ID
• Onboard the device into Microsoft Defender for Endpoint
• Confirm the device appeared in Microsoft Intune

INITIAL CONFIGURATION

Step 1: Create an Admin User

Logged into the Microsoft Entra admin center

Navigated to Users and created a new user

Assigned the user administrative privileges (Intune Administrator / Global Administrator for lab use)

Verified the user could access Microsoft Intune and Microsoft Defender portals

Result:
The admin user was created successfully with the required permissions.

Step 2: Assign Licenses

Opened the Microsoft 365 admin center

Assigned a Microsoft 365 license that included Microsoft Intune and Microsoft Defender for Endpoint to the admin user

Result:
Licensing was confirmed as active and valid.

DEVICE ENROLLMENT PROCESS

Step 3: Join the Windows Device to Entra ID

On the Windows device, opened Settings

Navigated to Accounts → Access work or school

Selected “Join this device to Microsoft Entra ID”

Signed in using the newly created admin user

Completed the join process and restarted the device

Result:
The device successfully joined Microsoft Entra ID.

PROBLEM ENCOUNTERED

Step 4: Device Did Not Appear in Microsoft Intune

After Entra ID join and successful login:

• The device did not appear under Devices in Microsoft Intune
• No check-in or enrollment status was visible
• The device could not be managed through Intune
• Defender onboarding could not complete properly

At this point, the device was joined to Entra ID but not managed by Intune.

TROUBLESHOOTING AND INVESTIGATION

Step 5: Verify Entra ID Join Status

On the Windows device, the join status was reviewed to confirm the device was properly connected to Entra ID.

Result:
The device showed as Entra ID joined, confirming the join process was successful.

# Step 6: Verify Intune Configuration

Logged into the Microsoft Intune admin center

Checked tenant settings and confirmed Intune was enabled

Reviewed MDM user scope settings

Finding:
The Windows device was not being enrolled into Intune automatically.

ROOT CAUSE IDENTIFICATION

# Step 7: Identify the Cause

During review of tenant configuration, it was discovered that Windows endpoint onboarding and Intune auto-enrollment prerequisites were not fully enabled.

This prevented:
• Automatic MDM enrollment
• Device visibility in Intune
• Proper Defender onboarding

The issue was not related to licensing or permissions but to missing onboarding configuration.

RESOLUTION

# Step 8: Enable Required Onboarding Settings

Updated Microsoft Defender and Intune settings to allow Windows device onboarding

Confirmed Intune MDM user scope included the admin user

Verified Windows enrollment was allowed under device restrictions

Step 9: Re-Onboard the Device

Restarted the Windows device

Triggered a manual sync from Access work or school settings

Allowed the device to re-check in with Intune

Result:
The device successfully enrolled into Intune.

VALIDATION

Step 10: Confirm Successful Enrollment

After remediation:

• The device appeared under Devices in Microsoft Intune
• The device status showed active and managed
• Microsoft Defender for Endpoint onboarding completed
• Endpoint telemetry became visible
• The device appeared in Defender and XDR portals

The issue was fully resolved.

LAB OUTCOME

This lab demonstrated how a Windows device can successfully join Entra ID yet fail to appear in Intune due to missing onboarding and enrollment configuration. By validating identity, licensing, MDM scope, and onboarding settings, the issue was identified and corrected.

SKILLS DEMONSTRATED

• User and role management in Microsoft Entra ID
• Windows device enrollment and identity validation
• Intune troubleshooting and MDM onboarding
• Microsoft Defender for Endpoint onboarding
• Real-world endpoint security problem solving


# Screenshots of my result:



verifying multifactor authen <img width="960" height="540" alt="multifactor authentication is active" src="https://github.com/user-attachments/assets/52de2e42-7631-430e-9f27-116d39142f46" />

 defender dected a malware <img width="960" height="540" alt="defender detected a malware" src="https://github.com/user-attachments/assets/dcef71d6-7cff-4f06-8896-08377c7e8034" />


microsoft endpoint defender was able to quarantine the virus <img width="960" height="540" alt="intune detected 3 malaware and quarantined them" 
                  src="https://github.com/user-attachments/assets/fbb0131c-0592-4950-b1d2-9cb11bdd7b52" />

ran a save malware code on my device to generate alerts to intune <img width="960" height="540" alt="executed a save malware to trigger alerts into my defender for endpoint" src="https://github.com/user-attachments/assets/cb108dce-5c4d-4bb7-a142-87073a737471" />
<img width="960" height="540" alt="creating an anti virus rule " src="https://github.com/user-attachments/assets/34e6488e-d522-4398-a829-020bceab9209" />

<img width="960" height="540" alt="testing firewall controls" src="https://github.com/user-attachments/assets/1711e9e2-e488-450f-84e7-c99d089be4db" />

<img width="736" height="197" alt="enabling multifactor authentication" src="https://github.com/user-attachments/assets/2c9cf2cb-0c00-4279-80a0-9d30bee8cb2e" />

<img width="813" height="490" alt="reviewing logs" src="https://github.com/user-attachments/assets/5264f9f3-a41c-4ee4-9bd6-8b61dfc747af" />

<img width="836" height="359" alt="Creating users" src="https://github.com/user-attachments/assets/d8f5b8f2-04e8-4a29-8759-7669257185c0" />

<img width="763" height="315" alt="groups created" src="https://github.com/user-attachments/assets/55853ca4-e6c7-416d-83ec-e32e2c28a54d" />

<img width="701" height="353" alt="soc roles based on job requirements" src="https://github.com/user-attachments/assets/1e28cae7-11b1-4491-b781-bd6b1ba80664" />

<img width="516" height="338" alt="defender for business" src="https://github.com/user-attachments/assets/28dfecee-b06c-4bf1-ac45-234f4f3b4872" />

<img width="392" height="386" alt="m defender for business" src="https://github.com/user-attachments/assets/1aed443f-1164-43c6-97ce-256e1464c834" />


<img width="960" height="540" alt="cresting a user with administrative priviledge" src="https://github.com/user-attachments/assets/c4882de2-2628-44be-ab99-76684666e7cb" />

<img width="960" height="540" alt="testing login security for user mimilapas" src="https://github.com/user-attachments/assets/4ed90d1d-195c-44b9-a923-accc23fbfcc2" />

<img width="960" height="540" alt="user was able signin" src="https://github.com/user-attachments/assets/d4186100-fd8a-41a2-ae25-31542fe4ca9c" />

<img width="960" height="540" alt="assign roles to new admin" src="https://github.com/user-attachments/assets/f1a8ee11-71c2-4f43-8b7b-4a34918ef1a3" /> 

<img width="960" height="540" alt="unboarding a new device " src="https://github.com/user-attachments/assets/dfbb1ed4-6105-4a37-9d02-c703395c93f0" />

successful onboard device <img width="960" height="540" alt="succcesful onboard a new device" src="https://github.com/user-attachments/assets/3304e1c6-1005-4f1f-bee7-a4f389795e39" />

<img width="960" height="540" alt="onboard" src="https://github.com/user-attachments/assets/2c870514-2e1c-479a-afa5-d7cc70f24024" />

<img width="960" height="540" alt="user was succesful log in" src="https://github.com/user-attachments/assets/3cb93f0d-7dbf-4a23-aa4a-18512beff3cd" />

<img width="960" height="540" alt="i casn the users device in my microsoft intune  admin center" src="https://github.com/user-attachments/assets/b8669fc3-f152-4fec-9692-59f1d818a2d1" />
<img width="960" height="540" alt="device is added" src="https://github.com/user-attachments/assets/52716efc-98cd-4dbd-a67c-3dc9d55d887b" />

<img width="960" height="540" alt="auditing sign in logs on intune" src="https://github.com/user-attachments/assets/d73ae933-6fb7-4f87-9cd2-92c0ba02d5e1" />

<img width="960" height="540" alt="auditing logs" src="https://github.com/user-attachments/assets/e80c5a0b-e96d-49fc-bd21-f4c2796c94d1" />


LAB STATUS

Completed
Reproducible
SOC and IT Support Relevant
