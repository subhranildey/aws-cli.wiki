* **How to list only the EC2 instances in a given Cloud-Formation stack?**

`aws ec2 describe-instances --query "Reservations[*].Instances[*].InstanceId[]" --filters "Name=tag:aws:cloudformation:stack-name,Values=stage111" --output=text | xargs -n1`