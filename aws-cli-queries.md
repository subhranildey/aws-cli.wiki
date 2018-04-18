_**Get the instance ids of cloud-formation stack**_

`aws ec2 describe-instances --query "Reservations[*].Instances[*].InstanceId[]" --filters "Name=tag-key,Values=aws:cloudformation:stack-name" "Name=tag:aws:cloudformation:stack-name,Values=stage53" --output=text | xargs -n1`
