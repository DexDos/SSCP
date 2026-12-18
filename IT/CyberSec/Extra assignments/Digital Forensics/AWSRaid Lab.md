---
tags:
  - IT/Digital-Forensics
  - aws/service/cloud-trail
  - IT/CS/SOC
Source:
  - https://cyberdefenders.org/blueteam-ctf-challenges/awsraid/
Tactics:
  - Persistence
  - Privilege Escalation
  - Credential Access
Additional:
  - "[[Splunk]]"
  - Spoilers
Date and time: 2026-12-18T17:16:00
---

## Overview
Investigate **AWS CloudTrail** logs using Splunk to identify unauthorized access, analyze configuration changes, and detect persistence mechanisms.

### Scenario
Your organization utilizes AWS to host critical data and applications. An incident has been reported that involves unauthorized access to data and potential exfiltration. The security team has detected unusual activities and needs to investigate the incident to determine the scope of the attack.

### Investigation and analysis
Let's perform an investigation in order to retrieve valuable information about present cloud security posture.

#### Task 1: Initial access

> Knowing which user account was compromised is essential for understanding the attacker's initial entry point into the environment. What is the username of the compromised user?

So when encountering Splunk we need to use the specific SPL query language (which is somewhat common to SQL with some slight deviations). Let's start by filtering actions by the storage source (AWS CloudTrail utilizes an S3 bucket to store logs). In our case we will need to filter by `index` and `eventName` to narrow down the results to the exact type of actions we need (access point):

![Pasted image 20261218163716.png](../../../../Cache/IMGs/Pasted%20image%2020261218163716.png)

The query returned 35 logs which is not a great amount, albeit we should apply aggregation in order to better assess the scale of the potential intrusion: 

![Pasted image 20261218164339.png](../../../../Cache/IMGs/Pasted%20image%2020261218164339.png)

Having applied the `stats count by sourceIPAddress` pipe, we now see the very one IP address which has attempted to retrieve an access multiple times. After we have studied all 10 events we discovered that it took 9 failed attempts before successfully logging in:

![Pasted image 20261218164446.png](../../../../Cache/IMGs/Pasted%20image%2020261218164446.png)

 Let's see if they were enumerating any usernames by applying aggregation:

![Pasted image 20261218164617.png](../../../../Cache/IMGs/Pasted%20image%2020261218164617.png)

So that we have discovered the `helpdesk.luke` account which might have been compromised. Surely, we need to stick to playbook and limit their access temporarily, while attempting to verify those actions with the employee directly. However, it is only a web lab and we have no EDR accessible. The SPL query:

```SPL
index="aws_cloudtrail" eventName="ConsoleLogin" sourceIPAddress="185.192.70.84"
| stats count by userIdentity.userName
```

Let's verify our guess by putting the username in:

![Pasted image 20261218164653.png](../../../../Cache/IMGs/Pasted%20image%2020261218164653.png)

So that this exact user was indeed compromised.

> Compromised user: `helpdesk.luke`

#### Task 2: s3 bucket access time

We now need to investigate actions this account has taken after being compromised. Being provided with a hint by the assignment, we may filter actions by source (source of an AWS log is an AWS service, which is being monitored and audited by CloudTrail). Since we need the first time that account has accessed an S3 bucket we shall add a `sort _time` pipe (there are many ways to do so):

![Pasted image 20261218170417.png](../../../../Cache/IMGs/Pasted%20image%2020261218170417.png)

The very first event we see among the results is the first one, since basic `sort _time` sorts events in an ascending order. We surely need to mention the username (`userIdentity.userName="helpdesk.luke"`) and action type (`eventName="GetObject"`). SPL query:

```SPL
index="aws_cloudtrail" userIdentity.userName="helpdesk.luke" eventName="GetObject" eventSource="s3.amazonaws.com"
| sort _time
```

Let's look if we found the right time:

![Pasted image 20261218170339.png](../../../../Cache/IMGs/Pasted%20image%2020261218170339.png)

> Time for the first access to an S3 object: `2023-11-02 09:55`

#### Task 3: DWG file exfiltration

Let's simply add an extension filtration using Regex (**wildcard**) (`"*.dwg"`):

![Pasted image 20261218170627.png](../../../../Cache/IMGs/Pasted%20image%2020261218170627.png)

It looks like we have found the bucket name pretty quickly the query returned us only one event. SPL query:

```SPL
index="aws_cloudtrail" userIdentity.userName="helpdesk.luke" eventName="GetObject" eventSource="s3.amazonaws.com" "*.dwg"
| sort _time
```

Let's see if our answer is correct:

![Pasted image 20261218170644.png](../../../../Cache/IMGs/Pasted%20image%2020261218170644.png)

> The bucket which has leaked the DWG file: `product-designs-repository31183937`

#### Task 4: Actions on Objectives

According to the [official AWS documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cloudtrail-logging-s3-info.html), all actions of an s3 bucket modification always start with `PutBucket...` prefix. So let's use the respective regex in order to filter these events:

![Pasted image 20261218170844.png](../../../../Cache/IMGs/Pasted%20image%2020261218170844.png)

By doing so we have once again discovered a single event of a kind. SPL query:

```SPL
index="aws_cloudtrail" userIdentity.userName="helpdesk.luke" eventName="PutBucket*" eventSource="s3.amazonaws.com"
| sort _time
```

Let's find out if we have solved it correctly:

![Pasted image 20261218170902.png](../../../../Cache/IMGs/Pasted%20image%2020261218170902.png)

> Bucket with compromised policies: `backup-and-restore98825501`

#### Task 5: Persistence investigation 

Since identities are objects of **IAM**, we will need to change the `eventSource` respectively. We also need to specify the action which might have been taken:

![Pasted image 20261218171135.png](../../../../Cache/IMGs/Pasted%20image%2020261218171135.png)

We have found two events. Let's see if these events refer to different multiple users created:

![Pasted image 20261218171204.png](../../../../Cache/IMGs/Pasted%20image%2020261218171204.png)

So the first event is `CreateLoginProfile` which is basically a method of authentication to the AWS Management Console . 

![Pasted image 20261218171228.png](../../../../Cache/IMGs/Pasted%20image%2020261218171228.png)

The second one is a `CreateUser` event, the exact type of event we were looking for. The first event simply is also referring us to the same new user. SPL query:

```SPL
index="aws_cloudtrail" sourceIPAddress="185.192.70.84" eventSource="iam.amazonaws.com" eventName="Create*"
```

Let's turn in the answer:

![Pasted image 20261218171252.png](../../../../Cache/IMGs/Pasted%20image%2020261218171252.png)

> Persistence, new user: `marketing.mark`

#### Task 6: Privilege Escalation investigation

Let's modify our query to filter for events where a user is added to a group by setting `eventName="AddUserToGroup"` attribute. We also need to focus on the account that has been created lately, so we will need to filter it within the `requestParameters.userName` attribute:

![Pasted image 20261218171439.png](../../../../Cache/IMGs/Pasted%20image%2020261218171439.png)

Luckily, we've found an only respective event featuring the addition of user `marketing.mark` to the group `Admins`. SPL query:

```SPL
index="aws_cloudtrail" sourceIPAddress="185.192.70.84" eventSource="iam.amazonaws.com" eventName="AddUserToGroup" requestParameters.userName="marketing.mark"
```

Let's try the group found

![Pasted image 20261218171513.png](../../../../Cache/IMGs/Pasted%20image%2020261218171513.png)

> Group that the *Persistence account* has been attempted to get attached to: `Admins`
### Summary

So that we have discovered a set of actions, which clearly aligns with known attacker behavior, which we can map directly to the MITRE ATT&CK matrix:

- Initial Access: Password Guessing (*T1110.001*)
- Exfiltration (*T1537*)
- Defense Evasion (*T1222.002*)
- Persistence: Create Cloud Account (*T1136.003*)
- Privilege escalation: Account Manipulation (*T1098*)

#### Main IOCs

IP: `185.192.70.84`
Compromised buckets: `product-designs-repository31183937` (leak), `backup-and-restore98825501` (policies modified)
Compromised user: `helpdesk.luke`
Persistence user: `marketing.mark`
#### Recommendations

##### Immediate actions

1) Containment:
	1) Block compromised accounts;
	2) Find and isolate nodes (services) which might have been also compromised;
2) Eradication:
	1) Detect all deviations and investigate actions in order to erase all possible actions held by the attacker;
	2) Destroy and create new *IaC* if necessary;
3) Recovery:
	1) Restore the access to the services being compromised.
##### Hardening

1) Enforce *The least privilege principle*;
2) Enforce password complexity validations;
3) Make sure employees use MFA;
4) Investigate how the password could have been picked within 10 attempts and make sure employees understand the password-safety principles (like not to share their passwords, not to store them on personal devices in basic notes with a mark "`My job password to aws: MakeAmericaGreatAgain111`" or whatever);
5) Configure automatic alerts (and possibly accounts disabling with SOAR) on:
	1) account creation
	2) policy modification
	3) password spraying 