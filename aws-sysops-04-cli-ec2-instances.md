# Using the AWS CLI to manage EC2 Instances, Storage, Networking
[AWS CLI EC2 reference](http://docs.aws.amazon.com/cli/latest/reference/ec2/index.html#cli-aws-ec2)

### Prerequisites

Before moving on you need to have set up at least:
- 1 Key Pair
- 1 VPC
- 1 Subnet in this VPC
- 1 Internet Gateway
- 1 Routing Table
	- with a default route to the Internet Gateway
	- and associated with the given Subnet
- 1 Security Group allowing SSH access from anywhere

### Launch an instance with a minimal set of options

[CLI reference: `run-instances`](http://docs.aws.amazon.com/cli/latest/reference/ec2/run-instances.html)

```sh
$ aws ec2 run-instances \
	--image-id ami-060cde69 \
	--count 1 \
	--instance-type t2.micro \
	--key-name sysops \
	--security-group-ids sg-bdc64dd6 \
	--subnet-id subnet-7b114a13
```

**NOTE**:
- In case no Security Group and/or no Subnet are provided, default assets will be picked by AWS and the instance will be placed in the default VPC, which is generally not a good option.

- Don't mix `--security-group-ids` with `--security-groups` as the latter would create a classic EC2 instance


### Adding Tags

#### Add Tags at instance creation with `--tag-specifications`

```sh
$ aws ec2 run-instances \
  # ...
  --tag-specifications \
	  'ResourceType=instance,Tags=[{Key=webserver,Value=production}]' \
	  'ResourceType=volume,Tags=[{Key=cost-center,Value=cc123}]'
```

- The `--tag-specifications` parameter can be used to add different sets of tags to a resource as well as to attached resources.

- This parameter is also available for other resources, such as Volumes.

##### Or add tags at anytime with the `create-tags` command
[CLI reference: `create-tags`](http://docs.aws.amazon.com/cli/latest/reference/ec2/create-tags.html)

First, inspect the newly created instance to get the EBS Volume id

```sh
$ aws ec2 describe-instances --instance-id i-0a3002a032002d2e7 \
  --query 'Reservations[*].Instances[*].BlockDeviceMappings[*].{
    EbsId: Ebs.VolumeId
  }' \
	--output table
```
```text
---------------------------
|    DescribeInstances    |
+-------------------------+
|          EbsId          |
+-------------------------+
|  vol-04eaea16134e6de51  |
+-------------------------+
```
_Note the instance's EBS Volume id: `vol-04eaea16134e6de51`_

NOTE:
- The [`describe-instance-attribute`](http://docs.aws.amazon.com/cli/latest/reference/ec2/describe-instance-attribute.html) command could also be used to describe the instance block devices:
- Only a subset of attributes is supported with this command.
```sh
$ aws ec2 describe-instance-attribute --instance-id i-0a3002a032002d2e7 \
  --attribute blockDeviceMapping
```

Then, add a new TAG on both the instance and the EBS volume

```sh
$ aws ec2 create-tags --resources \
  i-0a3002a032002d2e7 \
	vol-04eaea16134e6de51 \
	--tags Key='business-unit',Value='hooli.xyz'
```

Finally, verify on the console than the TAGs have been applied correctly.

NOTE:
- The `create-tags` command can be used to add a same set of tags to a variety of resources at once.

### Filtering EC2 instances by Tags

As usual the `--filters` parameter is handy to filter resources by Key/Values.

```sh
$ aws ec2 describe-instances \
  --filters Name='tag:business-unit',Values='hooli.xyz'
```

### Adding Storage

#### Specify Storage to attach at launch time

Each instance that you launch has an associated root device volume. You can the `--block-device-mappings` parameter to specify additional EBS volumes or instance store volumes to attach to an instance when it's launched.

Consider the following json specification for an EBS volume of 20GB

```json
[
   {
      "DeviceName":"/dev/sdf",
      "Ebs":{
         "VolumeSize":20,
         "DeleteOnTermination":false
      }
   }
]
```

We specify this specification to the `run-instances` as follows:

```sh
$ aws ec2 run-instances \
  # ...
  --block-device-mappings \
  '[{
    "DeviceName":"/dev/sdf", "Ebs": {
      "VolumeSize":20,
      "DeleteOnTermination":false
    }
  }]'
```

Now let's verify that we have 2 EBS volumes attached to our new instance:

```sh
$ aws ec2 describe-instances --instance-id i-0163c952eddc7bcb5 \
  --query 'Reservations[*].Instances[*].BlockDeviceMappings[*]'
```
```json
[
    {
        "DeviceName": "/dev/sda1",
        "Ebs": {
            "Status": "attached",
            "DeleteOnTermination": true,
            "VolumeId": "vol-0882409703375c1c0",
            "AttachTime": "2017-05-12T20:10:17.000Z"
        }
    },
    {
        "DeviceName": "/dev/sdf",
        "Ebs": {
            "Status": "attached",
            "DeleteOnTermination": false,
            "VolumeId": "vol-0c891f8387b1df519",
            "AttachTime": "2017-05-12T20:10:17.000Z"
        }
    }
]
```

Let's now consider the following block storage specifications:

This one adds an EBS volume, mapped to /dev/sdf, based on a snapshot.

```json
[
   {
      "DeviceName":"/dev/sdf",
      "Ebs":{
         "SnapshotId":"snap-xxxxxxxx"
      }
   }
]
```
```sh
--block-device-mappings \
  '[{
    "DeviceName": "/dev/sdf", "Ebs": {
      "SnapshotId":"snap-xxxxxxxx"
    }
  }]'
```

**NOTE**:
- When you specify a snapshot, it isn't necessary to specify a volume size, but if you do, it must be greater than or equal to the size of the snapshot.


The following one adds two instance store volumes.

```json
[
   {
      "DeviceName":"/dev/sdf",
      "VirtualName":"ephemeral0"
   },
   {
      "DeviceName":"/dev/sdg",
      "VirtualName":"ephemeral1"
   }
]
```
```sh
--block-device-mappings \
  '[
    {"DeviceName": "/dev/sdf", "VirtualName": "ephemeral0"},
    {"DeviceName":"/dev/sdg","VirtualName":"ephemeral1"}
  ]'
```

NOTE:
- The number of instance store volumes available to your instance depends on its instance type.

#### Hot-Attach volume on already launched instances
[CLI Reference: `create-volume`](http://docs.aws.amazon.com/cli/latest/reference/ec2/create-volume.html)  
[CLI Reference: `attach-volume`](http://docs.aws.amazon.com/cli/latest/reference/ec2/attach-volume.html)

##### Basics

First, create a new volume with the `create-volume`. Let's start with an EBS volume of 8GB with no further options:

NOTE:
- Volume type `gp2` stands for general purpose SSD

```sh
$ aws ec2 create-volume --volume-type gp2 --size 20 \
  --availability-zone eu-central-1a \
	--tag-specifications \
	  'ResourceType=volume,Tags=[{Key=Name, Value=MyNewVolume}]'
```
```json
{
    "AvailabilityZone": "eu-central-1a",
    "Tags": [
        {
            "Value": "MyNewVolume",
            "Key": "Name"
        }
    ],
    "Encrypted": false,
    "VolumeType": "gp2",
    "VolumeId": "vol-0495fd646c73df59d",
    "State": "creating",
    "Iops": 100,
    "SnapshotId": "",
    "CreateTime": "2017-05-13T07:50:29.234Z",
    "Size": 8
}
```

_Note the VolumeId: `vol-0495fd646c73df59d`_

Next, attach this volume to an existing EC2 instance with the `attach-volume` command:

```sh
$ aws ec2 attach-volume \
  --volume-id vol-0495fd646c73df59d \
	--instance-id i-0163c952eddc7bcb5 \
	--device /dev/sdf
```
```json
{
    "AttachTime": "2017-05-13T08:00:43.169Z",
    "InstanceId": "i-0163c952eddc7bcb5",
    "VolumeId": "vol-0495fd646c73df59d",
    "State": "attaching",
    "Device": "/dev/sdf"
}
```

Finally, confirm that the volume was successfully attached:

```sh
aws ec2 describe-instances --instance-id i-0163c952eddc7bcb5 \
  --query 'Reservations[*].Instances[*].BlockDeviceMappings[*]'
```

All good ? 👍

##### Go further !

`create-volume` can be called with other interesting options:
- `--snapshot-id  (string)` to create a volume from a snapshot
- `--iops (integer)` to configure the number of I/O operations per second (IOPS) to provision for the volume
- `--encrypted (boolean)` to control whether the volume should be encrypted
	- `--kms-key-id` should then be used to specify a non-default encryption key

Other commands exist to:
- `describe-volumes`
- `modify-volume`
- `detach-volume`
- `delete-volume`
- ...

### Networking

#### Elastic IPs
[CLI Reference: `allocate-address`](http://docs.aws.amazon.com/cli/latest/reference/ec2/allocate-address.html)  
[CLI Reference: `associate-address`](http://docs.aws.amazon.com/cli/latest/reference/ec2/associate-address.html)

The `allocate-address` command lets you acquire an Elastic IP address (EIP)

```sh
$ aws ec2 allocate-address --domain vpc
```
```json
{
    "PublicIp": "35.158.2.14",
    "Domain": "vpc",
    "AllocationId": "eipalloc-e07e2389"
}
```

_Note the `AllocationId`: `eipalloc-e07e2389`_

**NOTE**:
- the `--domain` parameter determines whether the EIP should be allocated on EC2-classic or in a VPC

Next, we associate the newly created EIP with an existing EC2 instance:

```sh
$ aws ec2 associate-address \
  --instance-id i-0163c952eddc7bcb5 \
  --allocation-id eipalloc-e07e2389
```
```json
{
    "AssociationId": "eipassoc-c6d393ad"
}
```

Now verify the EIP has been correctly allocated:

```sh
$ aws ec2 describe-instances --instance-id i-0a3002a032002d2e7 \
  --query 'Reservations[*].Instances[*].NetworkInterfaces[*].PrivateIpAddresses[*].{
    privateIP: PrivateIpAddress,
    EIP: Association.PublicIp
  }'
```
```json
[
		{
				"EIP": "35.158.2.14",
				"privateIP": "10.0.0.194"
		}
]
```

**NOTE**:
- You can also control on which network interface and which private IP address you associate an EIP with the `--network-interface-id` and `--private-ip-address` parameters

#### Network interfaces
[CLI Reference: `create-network-interface`](http://docs.aws.amazon.com/cli/latest/reference/ec2/create-network-interface.html)  
[CLI Reference: `attach-network-interface`](http://docs.aws.amazon.com/cli/latest/reference/ec2/attach-network-interface.html)  
[CLI Reference: `assign-private-ip-addresses`](http://docs.aws.amazon.com/cli/latest/reference/ec2/assign-private-ip-addresses.html)

The `create-network-interface` command lets you create a new Elastic Network Interface (ENI).

```sh
$ aws ec2 create-network-interface --subnet-id subnet-7b114a13 \
	--groups sg-bdc64dd6 \
  --private-ip-address 10.0.0.10 \
  --description "my network interface"
```
```json
{
    "NetworkInterface": {
        "Status": "pending",
        "MacAddress": "02:da:01:e5:ff:59",
        "VpcId": "vpc-e8099680",
        "Description": "my network interface",
        "NetworkInterfaceId": "eni-1c600173",
        "PrivateIpAddresses": [
            {
                "Primary": true,
                "PrivateIpAddress": "10.0.0.10"
            }
        ],
				// ...
    }
}
```

_Note the `NetworkInterfaceId`: `eni-1c600173`_

**NOTE**:
- Of course the provided IP address must match the subnet's range. Here the subnet is 10.0.0.0/24
- The `create-network-interface` command does not support the `--tag-specifications` parameter, you can add TAGs using the `create-tags` command, for example a Name to display in the AWS console.
```sh
$ aws ec2 create-tags --resource eni-1c600173 \
  --tags Key=Name,Value=MyNetworkInterface
```

Next, let's add a new private IP address to this network interface.

```sh
$ aws ec2 assign-private-ip-addresses \
  --network-interface-id eni-1c600173 \
  --private-ip-addresses 10.0.0.111
# The command does not return anything
```

Now inspect the network interface to confirm the secondary private IP address has been allocated correctly:

```sh
$ aws ec2 describe-network-interfaces --network-interface-id eni-1c600173 \
  --query 'NetworkInterfaces[*].PrivateIpAddresses'
```
```json
[
		{
				"Primary": true,
				"PrivateIpAddress": "10.0.0.10"
		},
		{
				"PrivateDnsName": "",
				"Primary": false,
				"PrivateIpAddress": "10.0.0.111"
		}
]
```

Next, attach the newly created ENI to an existing instance with the `attach-network-interface` command:

```sh
$ aws ec2 attach-network-interface \
  --network-interface-id eni-1c600173 \
  --instance-id i-0a3002a032002d2e7 \
  --device-index 1
```
```json
{
    "AttachmentId": "eni-attach-13070d7d"
}

```
**NOTE**:
- The `--device-index` must not be already be used by another interface attached to this instance.

Now as a follow-up on EIPs we can take a moment to move the EIP we allocated earlier on this secondary private address:

```sh
$ aws ec2 associate-address \
  --allocation-id eipalloc-e07e2389 \
  --network-interface-id eni-1c600173 \
  --private-ip-address 10.0.0.111
```
```json
{
    "AssociationId": "eipassoc-82e7a7e9"
}
```

**NOTE**:
- An EIP can be moved from a private IP address to another without further precautions

Once more, inspect the instance's network interface to verify the EIP has been correctly associated:

```sh
aws ec2 describe-instances --instance-id i-0a3002a032002d2e7 \
  --query \
	 'Reservations[*].Instances[*].NetworkInterfaces[*].{
	   interface: NetworkInterfaceId,
     privateIPs: PrivateIpAddresses[*].{
       privateIP:PrivateIpAddress,
       EIP:Association.PublicIp
	   }
   }' \
	 --output table
```
```text
---------------------------------
|       DescribeInstances       |
+-------------------------------+
|           interface           |
+-------------------------------+
|  eni-de2d4cb1                 |
+-------------------------------+
||         privateIPs          ||
|+---------+-------------------+|
||   EIP   |     privateIP     ||
|+---------+-------------------+|
||  None   |  10.0.0.194       ||
|+---------+-------------------+|

+-------------------------------+
|           interface           |
+-------------------------------+
|  eni-1c600173                 |
+-------------------------------+
||         privateIPs          ||
|+--------------+--------------+|
||      EIP     |  privateIP   ||
|+--------------+--------------+|
||  None        |  10.0.0.10   ||
||  35.158.2.14 |  10.0.0.111  ||
|+--------------+--------------+|
```

👍 Excellent ! 👏
