Welcome to the awsconfig wiki!

### AWS GPU Setup

1. Log into AWS or Sign Up to create a new account: https://aws.amazon.com

1.  AWS does not allow you to create gpu-based servers without requesting special access so you need to create a request in https://console.aws.amazon.com/contact-us/ec2-request (response time approximately 24 hours)

     * Regarding: *Service Limit Increase
     * Limit Type: EC2 Instances 
     * Select the region:
     * Primary Instance Type: p2.xlarge
     * New limit value: 1
     * Use Case Description: fast.ai MOOC

     AWS users for a while can find they already have access, then skip this step.