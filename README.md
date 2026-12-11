# IAM-policies-for-EC2-termination
Can user who's name is  Sana terminate the lab’s virtual server? Write one IAM policy that allows the request and another that denies it. Then test what happens when both apply.

Allowed:
{
"Version": "2012-10-17",
"Statement": [
{
"Sid": "Statement1",
"Effect": "Allow",
"Action": "ec2:TerminateInstances",
"Resource": [
"arn:aws:ec2:ap-south-1:212199569712:instance/i-04ee9ec3ee03cfe36a",
"arn:aws:ec2:ap-south-1:212199569712:instance/i-0172d3a742aa2283b"
]
}
]
}
Denied:
{
"Version": "2012-10-17",
"Statement": [
{
"Sid": "Statement1",
"Effect": "Deny",
"Action": "ec2:TerminateInstances",
"Resource": [
"arn:aws:ec2:ap-south-1:212199569712:instance/i-04ee9ec3ee03cfe36a",
"arn:aws:ec2:ap-south-1:212199569712:instance/i-0172d3a742aa2283b"
]
}
]
}

