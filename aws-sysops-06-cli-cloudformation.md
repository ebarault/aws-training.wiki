# Automating Cloud deployments with AWS CloudFormation
[AWS CLI Cloudformation reference](http://docs.aws.amazon.com/cli/latest/reference/cloudformation/)  
[AWS Cloudformation Resource types reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-template-resource-type-ref.html)

### Setting the stage:  [**cloudformation-01-vpc.json**](https://github.com/ebarault/aws-training/blob/master/cloudformation-01-vpc.json)

#### Validating a template

```sh
$ aws cloudformation validate-template \
  --template-body file://cloudformation-01-vpc.json
```
```json
{
    "Parameters": []
}
```

#### Creating the stack

```sh
$ aws cloudformation create-stack --stack-name myStack \
  --template-body file://cloudformation-01-vpc.json
```
```json
{
    "StackId": "arn:aws:cloudformation:eu-central-1:832922743754:stack/myStack/567a97b0-3b40-11e7-b64e-500c52a6cefe"
}
```

#### Describing stack events

```sh
$ aws cloudformation describe-stack-events --stack-name myStack
```
```json
{
    "StackId": "arn:aws:cloudformation:eu-central-1:832922743754:stack/myStack/c42595c0-3b41-11e7-9060-500c52a6ce9a", 
    "EventId": "myVPC-CREATE_IN_PROGRESS-2017-05-17T20:45:34.234Z", 
    "ResourceStatus": "CREATE_IN_PROGRESS", 
    "ResourceType": "AWS::EC2::VPC", 
    "Timestamp": "2017-05-17T20:45:34.234Z", 
    "StackName": "myStack", 
    "ResourceProperties": "{\"InstanceTenancy\":\"dedicated\",\"CidrBlock\":\"10.0.0.0/16\",\"EnableDnsSupport\":\"false\",\"EnableDnsHostnames\":\"false\",\"Tags\":[{\"Value\":\"CloudFormationVPC\",\"Key\":\"Name\"}]}\n", 
    "PhysicalResourceId": "", 
    "LogicalResourceId": "myVPC"
},
// ...
```

#### Describing a stack

```sh
$ aws cloudformation describe-stacks --stack-name myStack
```
```json
{
    "Stacks": [
        {
            "StackId": "arn:aws:cloudformation:eu-central-1:832922743754:stack/myStack/c42595c0-3b41-11e7-9060-500c52a6ce9a", 
            "Tags": [], 
            "CreationTime": "2017-05-17T20:45:30.786Z", 
            "StackName": "myStack", 
            "NotificationARNs": [], 
            "StackStatus": "CREATE_COMPLETE", 
            "DisableRollback": false
        }
    ]
}
```

#### Listing stack resources

```sh
$ aws cloudformation list-stack-resources --stack-name
```

### Updating the stack

#### Adding subnets [**cloudformation-02-subnets.json**](https://github.com/ebarault/aws-training/blob/master/cloudformation-02-subnets.json)

```sh
$ aws cloudformation update-stack --stack-name myStack \
  --template-body file://cloudformation-02-subnets.json
```

#### Adding gateways: [**cloudformation-03-gateways.json**](https://github.com/ebarault/aws-training/blob/master/cloudformation-03-gateways.json)

```sh
$ aws cloudformation update-stack --stack-name myStack \
  --template-body file://cloudformation-03-gateways.json
```

#### Adding route tables: [**cloudformation-04-rtb-routes.json**](https://github.com/ebarault/aws-training/blob/master/cloudformation-04-rtb-routes.json)

```sh
$ aws cloudformation update-stack --stack-name myStack \
  --template-body file://cloudformation-04-rtb-routes.json
```

#### Adding instances, inputs and outputs: [**cloudformation-05-instances.json**](https://github.com/ebarault/aws-training/blob/master/cloudformation-05-instances.json)

```sh
$ aws cloudformation update-stack --stack-name myStack \
  --template-body file://cloudformation-05-instances.json \
  --parameter ParameterKey=KeyPair,ParameterValue=sysops
```

### Updating a stack with change sets

#### Creating change sets

```sh
$ aws cloudformation create-change-set --stack-name myStack \
  --template-body file://cloudformation-05-instances.json \
  --parameter ParameterKey=KeyPair,ParameterValue=sysops \
  --change-set-name myUpdateChangeSet
```
```json
{
    "StackId": "arn:aws:cloudformation:eu-central-1:832922743754:stack/myStack/80609f70-3b5e-11e7-8efd-500c52a6ce62", 
    "Id": "arn:aws:cloudformation:eu-central-1:832922743754:changeSet/myUpdateChangeSet/ca7c7b78-c5ed-43f8-9ee6-943ce01115cf"
}
```

#### Reviewing change sets

```sh
$ aws cloudformation describe-change-set --stack-name myStack \
  --change-set-name myUpdateChangeSet
```

#### Executing change sets

```sh
$ aws cloudformation execute-change-set --stack-name myStack \
  --change-set-name myUpdateChangeSet
```

### Estimating the costs of the stack

```sh
$ aws cloudformation estimate-template-cost \
  --template-body file://cloudformation-05-instances.json \
  --parameter ParameterKey=KeyPair,ParameterValue=sysops
```
```json
{
    "Url": "http://calculator.s3.amazonaws.com/calc5.html?key=cloudformation/e7358aa9-34dd-458f-af42-778591d1d1ba"
}
```

### Deleting the stack

```sh
aws cloudformation delete-stack --stack-name myStack
```
