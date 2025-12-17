[Pulled from here](https://docs.aws.amazon.com/parallelcluster/latest/ug/install-pcui-v3.html)

Chose US-East2 (availability of c6a and hpc6a nodes)

Specified version 3.13.0. Newest as of this writing was 3.14.0 but it had a few more bugs. As of this writing, prod suggestion was 3.12.0, so this was a compromise.

Check out CloudFormation to watch build, should take a few minutes. You'll get an email with a temporary password to reset at first login.

This YAML should get you most of the way there, make mods accordingly.

```
Imds:
  ImdsSupport: v2.0
HeadNode:
  InstanceType: c6a.2xlarge          <- $223/mo as of this writing
  Imds:
    Secured: true
  Ssh:
    KeyName: [PEM key, needs to have ED25519 encryption with Ubuntu 22.04]
  LocalStorage:
    RootVolume:
      VolumeType: gp3
      Size: 512        <- enough space to install Mamba/Conda envs, Matlab, etc. Not visible to compute nodes.
  Networking:
    SubnetId: [your subnet to run on, preferably compute and head nodes are in same sub-region, e.g. us-east-2b]
Scheduling:
  Scheduler: slurm
  SlurmQueues:
    - Name: hpc6a-48xlarge             <- $2.88/hr on-demand as of this writing
      AllocationStrategy: lowest-price
      ComputeResources:
        - Name: hpc6a-48xlarge-cr-0
          Instances:
            - InstanceType: hpc6a.48xlarge
          MinCount: 0
          MaxCount: 4
          Efa:
            Enabled: true              <- Elastic Fiber Adapter, essential for performance for >1 compute node jobs
      ComputeSettings:
        LocalStorage:
          RootVolume:
            VolumeType: gp3
      Networking:
        SubnetIds:
          - [your subnet to run on, preferably compute and head nodes are in same sub-region, e.g. us-east-2b]
        PlacementGroup:
          Enabled: true
  SlurmSettings: {}
Region: us-east-2
Image:
  Os: ubuntu2204
SharedStorage:                         <- Fast Lustre storage for shared (login + compute nodes) storage
  - Name: FsxLustre0
    StorageType: FsxLustre
    MountDir: /shared
    FsxLustreSettings:
      DeletionPolicy: Delete           <- Delete after cluster is deleted so you don't have zombie volumes
      StorageCapacity: 1200            <- Storage in increments of 1.2TB ($125/mo per 1.2TB with compression)
      DeploymentType: PERSISTENT_2     <- Best storage for scratch jobs
      PerUnitStorageThroughput: 250    <- Slightly faster than default (125MB/s)
      DataCompressionType: LZ4         <- 50% savings on storage, no apparent impact on performance
Tags:
  - Key: parallelcluster-ui
    Value: 'true'
```

Build ParallelCluster, will take about a half-hour or so. Wait until ParallelCluster shows _Cluster Status:_ **Create complete**

Instances, Type: HeadNode, Login to Public IP e.g. `ssh -i [PEM key] ubuntu@18.222.22.50`