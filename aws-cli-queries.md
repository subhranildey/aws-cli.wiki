**How to list only the EC2 instances in a given Cloud-Formation stack?**

    aws ec2 describe-instances --query "Reservations[*].Instances[*].InstanceId[]" --filters "Name=tag:aws:cloudformation:stack-name,Values=stage111" --output=text | xargs -n1

**Add Suspneded-Process in Auto Scaling Group**

    aws autoscaling suspend-processes --auto-scaling-group-name stage111-NodeGroup-JCPVBF3MSPUV --scaling-processes AlarmNotification Launch

**Resume Supsended-Process of ASG**

    aws autoscaling resume-processes --auto-scaling-group-name stage111-NodeGroup-JCPVBF3MSPUV --scaling-processes AlarmNotification Launch