# sas_interview_exercise

# Primary concerns
- minimizing burden on the customer
- minimizing blast radius (if one customer deployment fails, it shouldn't affect the others)
- visibility (it should be easy to see outcomes even when the customer's side of things can't be freely accessed)

# Assertions
The placeholder ID of the AWS account used by this pipeline is `123456789012`.

The pipeline supports a single app which is deployed to an AWS account for each customer.

Each customer will only have one webserver backend API, which will be proxied to via the `/api` path prefix at their website's address.

Each customer must create the certificate for their website in AWS ACM.

# Customer burden
All the customer has to do is:
- upload/create a certificate for their website in AWS ACM
- create the [customer.yml](cloudformation/customer.yml) stack
- put their desired website files in the bucket created by the aforementioned stack which will be named `${CustomerAwsAccountId}_flandis_webserver`
- share the address and port for their webserver backend API 
- share their AWS account ID and AWS ACM certificate ARN

# How it works
Customer information needs to be added to:
- the [cicd.yml](cloudformation/cicd.yml) stack
- the [build_and_deploy.yml](.github/workflows/build_and_deploy.yml) Github Actions file (both the recognized `workflow_dispatch` choices and the `matrix` for the job)

Afterwards, any published release of this repository will trigger a job for each customer which builds a new image for the customer's nginx webserver and deploys it via the [app.yml](cloudformation/app.yml) stack to the customer's AWS account.

Alternatively, the Github Actions workflow can be manually triggered for a single customer.

# Scalability
Github's Enterprise tier can support 500 concurrent jobs. With one job per customer, builds and deployments for 100 customers should all be handled in O(1) time instead of O(n) time.

CloudFormation has a limit of 500 resources per stack (see https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cloudformation-limits.html). The [cicd.yml](cloudformation/cicd.yml) stack creates 3 resources per customer, so 100 customers will fit within that limit. Onboarding more customers would necessitate factoring out those per-customer resources into nested stacks using a shared template.

# Visibility
Github Actions allows for easily accessible logs for each job, so it's always easy to see what happened for each individual build and subsequent attempt to kick off a CloudFormation deployment.

While the subsequent outcome of CloudFormation isn't accessible for us to witness, by establishing an SNS topic in the pipeline's own AWS account which permits CloudFormation to report results back to us on behalf of each customer's AWS account, we can get feedback for successes and learn of what goes wrong. But realistically, more information may be required for debugging, and for that, the ([customer.yml](cloudformation/customer.yml)) stack would have to be extended to include read-only permissions (and maybe even write permissions) for a higher level of visibility.

# Compromises and further considerations
The pipeline only supports the `us-east-1` AWS region. It could be extended to support other AWS regions by adding that to the per-customer information tracked in [build_and_deploy.yml](.github/workflows/build_and_deploy.yml) and modifying the cloudformation deployment step accordingly.

While the Github Actions workflow can be manually triggered on demand for any customer, if a customer wants to make frequent updates to their website, it could quickly become painful to have to subsequently manually trigger a build and deployment each time due to how the pipeline builds per-customer nginx images with static files. A possible improvement would be to use a more advanced nginx configuration that simply proxies to S3 akin to https://blog.nginx.org/blog/using-nginx-as-object-storage-gateway, but this complicates the setup and increases maintenance burden because it requires the introduction of AWS keys.

I only permitted one webserver backend API for each customer because it allows for the nginx config template and corresponding ECS Task Definition configuration to both be concise.

It's always important to constrain permissions to only what is absolutely necessary. This is even more important for a SaaS design like this since a customer is trusting us to make responsibly limited use of their own AWS account. However, for the sake of increased legibility and time constraints (realistically, trial and error experimentation is often required to identify the full set of necessary permissions), I didn't constrain the IAM permissions in this exercise accordingly.

Fargate is a dubious hosting choice for a webserver because it has high minimum resource allocations with a cost to match. Using EC2-hosted ECS with tiny instances would likely be perfectly satisfactory for less cost. However, using Fargate in this exercise results in a less overwhelming CloudFormation stack to read through, and from a realistic maintenance perspective, it does lend the noteworthy benefit of never having to worry about rotating AMIs.

I didn't include AutoScaling for much the same reason that I used Fargate: it's fewer resources to have to read through in the template.

# Secrets
This design obviates the need for secrets (AWS keys and Github tokens). While this wasn't part of the exercise's requirements, I think it's worth acknowledging that using federation is nice because it's more secure and reduces the maintenance burden.

Through the [cicd.yml](cloudformation/cicd.yml) stack, Github Actions is equipped to authorize itself to AWS through federation.

Through the ([customer.yml](cloudformation/customer.yml)) stack, it can subsequently directly assume a role in each customer's account.
