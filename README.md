# EXPERIMENT 5: Auditing Cloud Activity Using AWS CloudTrail

## Objective

To audit and monitor cloud activity in AWS using AWS CloudTrail by viewing and analyzing recorded AWS events and identifying important audit information such as user identity, event name, event time, AWS service, region, and operation status.

## Requirements

- AWS Account
- Web Browser
- Internet Connection
- Amazon S3 Access
- AWS CloudTrail

---

## PART A — ACCESS AWS CLOUDTRAIL

### Step 1: Login to AWS

1. Open the [AWS Management Console](https://console.aws.amazon.com/).
2. Sign in using your AWS account.
3. In the AWS search bar, type **CloudTrail**.
4. Select **AWS CloudTrail**.

**Screenshot 1: AWS CloudTrail Dashboard**

<!-- Add Screenshot 1 here -->
<img width="1913" height="1078" alt="Screenshot 2026-12-02 085234" src="https://github.com/user-attachments/assets/f7252178-370b-46fa-a58c-9a6ebfcc1dc3" />


### Step 2: Open Event History

1. In the CloudTrail navigation menu, select **Event history**.
2. CloudTrail displays recent AWS activity.
3. Review the available events.

The Event History page may display the following information:

- Event Time
- Username
- Event Name
- Event Source
- Resource Type
- Resource Name

**Screenshot 2: CloudTrail Event History**

<!-- Add Screenshot 2 here -->

<img width="1917" height="1087" alt="Screenshot 2026-12-02 085305" src="https://github.com/user-attachments/assets/14929506-258b-4391-ad89-ca947354a648" />


---

## PART B — ANALYZE A CLOUDTRAIL EVENT

### Step 3: Select an Event

1. From the Event History list, select an S3-related event.
2. Click the event to open its details.
3. Examine the event information and event record (JSON).
4. For this experiment, a `CreateBucket` event can be used.

### Step 4: Analyze the CreateBucket Event

The `CreateBucket` event indicates that an Amazon S3 bucket creation operation occurred.

**Observation Table 1: CreateBucket Event**

| Parameter | Observation |
|---|---|
| Event Time | October 31, 2026, 10:19:31 (UTC+05:30)|
