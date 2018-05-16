**How to list only the EC2 instances in a given Cloud-Formation stack?**

    aws ec2 describe-instances --query "Reservations[*].Instances[*].InstanceId[]" --filters "Name=tag:aws:cloudformation:stack-name,Values=stage111" --output=text | xargs -n1

**Add Suspneded-Process in Auto Scaling Group**

    aws autoscaling suspend-processes --auto-scaling-group-name stage111-NodeGroup-JCPVBF3MSPUV --scaling-processes AlarmNotification Launch

**Resume Supsended-Process of ASG**

    aws autoscaling resume-processes --auto-scaling-group-name stage111-NodeGroup-JCPVBF3MSPUV --scaling-processes AlarmNotification Launch

**Find out an instance is part of which ELBs**

    aws elb describe-load-balancers | jq -r '.LoadBalancerDescriptions[] | select(.Instances[].InstanceId == "i-random") | .LoadBalancerName '

**Get id from name**

    aws ec2 describe-instances --filters 'Name=tag:Name,Values=use1x-mms-qa' --output text --query 'Reservations[*].Instances[*].InstanceId'