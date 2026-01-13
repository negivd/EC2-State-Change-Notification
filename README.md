# Assignment 14: Monitor EC2 Instance State Changes using AWS Lambda, Boto3, and SNS

## Objective
Automatically monitor EC2 instance state changes and send email notifications whenever an instance is **started** or **stopped**.

---

## Architecture Overview
When an EC2 instance changes its state, AWS generates an event.  
This event is captured by **EventBridge**, which triggers a **Lambda function**.  
The Lambda function processes the event and sends a notification using **SNS**.

Flow:
EC2 → EventBridge → Lambda → SNS → Email

---

## AWS Services Used
- Amazon EC2
- Amazon EventBridge
- AWS Lambda (Python + Boto3)
- Amazon SNS
- AWS IAM
- Amazon CloudWatch (logs)

---

## Step-by-Step Implementation

### 1. SNS Topic Setup
1. Open **Amazon SNS** console.
2. Create a **Standard Topic** named:
3. Create an **Email subscription** to the topic.
4. Confirm the subscription from the email received.

---

### 2. IAM Role for Lambda
Create an IAM role with the following permissions:
- `AmazonEC2ReadOnlyAccess`
- `AmazonSNSFullAccess`
- `AWSLambdaBasicExecutionRole`

Role name used:
vishi-ambda-ec2-state-sns-role

This role allows Lambda to:
- Read EC2 state information
- Publish messages to SNS
- Write logs to CloudWatch

---

### 3. Lambda Function Creation
- Function name:
vishi-ec2-state-change-notifier
- Runtime: **Python 3.x**
- Execution role: `lambda-ec2-state-sns-role`

---

### 4. Lambda Function Code

```python
import json
import boto3

sns_client = boto3.client('sns')

SNS_TOPIC_ARN = "arn:aws:sns:us-west-1:975050024946:ec2-state-change-topic"

def lambda_handler(event, context):
  state = event['detail']['state']

  # Ignore intermediate states
  if state not in ["running", "stopped"]:
      return {
          "statusCode": 200,
          "body": "Intermediate state ignored"
      }

  instance_id = event['detail']['instance-id']
  region = event['region']
  time = event['time']

  message = f"""
EC2 Instance State Changed

Instance ID: {instance_id}
New State: {state}
Region: {region}
Time: {time}
"""

  sns_client.publish(
      TopicArn=SNS_TOPIC_ARN,
      Subject="EC2 State Change Notification",
      Message=message
  )

  return {
      "statusCode": 200,
      "body": json.dumps("Notification sent")
  }
```
### 5. EventBridge Rule Configuration

A rule was created using the AWS-managed EC2 event source.

Event source: AWS services  
Service: EC2  
Event type: EC2 Instance State-change Notification  
Event bus: default  
Target: Lambda function vishi-ec2-state-change-notifier  

This ensures the rule reliably captures EC2 state-change events.

---

### 6. Lambda Invocation Permission

EventBridge was granted permission to invoke the Lambda function using a resource-based policy:

{
  "Effect": "Allow",
  "Principal": {
    "Service": "events.amazonaws.com"
  },
  "Action": "lambda:InvokeFunction",
  "Condition": {
    "ArnLike": {
      "AWS:SourceArn": "arn:aws:events:us-west-1:975050024946:rule/vishi-ec2-state-change-rule"
    }
  }
}

---

### 7. Testing

Stop a running EC2 instance.  

Start the same EC2 instance.  

Verify:  
- Lambda invocation in CloudWatch Logs  
- Single email notification per start/stop action  

---

### Important Note

EC2 generates multiple state-change events for a single action:

Start: pending → running  
Stop: stopping → stopped  

To avoid duplicate notifications, the Lambda function filters and sends emails only for terminal states (running, stopped)


### Screenshots:

#### SNS subscription created:
<img width="940" height="352" alt="image" src="https://github.com/user-attachments/assets/3d8d6299-2604-4fa7-8c31-1596f4d9cf8a" />

#### IAM Role created for Lambda:
<img width="940" height="442" alt="image" src="https://github.com/user-attachments/assets/4c5340e1-9054-46ed-911c-ae5088fc825a" />

#### Lamda Function:
<img width="940" height="588" alt="image" src="https://github.com/user-attachments/assets/e9abfc15-aa5e-4b51-9613-50c388df8e9b" />

#### EventBridge Rule:
<img width="940" height="380" alt="image" src="https://github.com/user-attachments/assets/9e69849f-2fa8-4495-82aa-77ab6305f7bc" />

#### Testing: Change Instance State stopped to start:
<img width="940" height="466" alt="image" src="https://github.com/user-attachments/assets/56100793-d6f0-43d8-a9c6-ee387d2e5ca1" />

#### Email Notification:
<img width="940" height="404" alt="image" src="https://github.com/user-attachments/assets/333a8269-3d32-47e5-8358-f1254261d094" />
<img width="940" height="391" alt="image" src="https://github.com/user-attachments/assets/b57c8815-3c36-4e6b-9e2e-3b7ddd40fdd5" />


### Outcome

EC2 state changes are monitored automatically.  
Email notifications are sent reliably.  
Duplicate notifications are avoided.  
Solution is production-ready and scalable.

---


### Conclusion

This assignment demonstrates event-driven automation using AWS native services.  
The solution is simple, efficient, and follows AWS best practices for monitoring and notifications.

## 👨‍💻 Author

Vishwadeep Negi  
AWS | DevOps | EC2 Stat Change Notification
