Terraform scripts will create:
- test infrastructure
- production infrastructure for new networks

Terraform script should include:

- two [bootnodes](https://github.com/oraclesorg/deployment-playbooks/blob/master/bootnode.yml) for RPC in one region, e.g., us-east-1
- one load balancer with two bootnodes for RPC included
- one [mining](https://github.com/oraclesorg/deployment-playbooks/blob/master/mining.yml) node 
- two [bootnodes](https://github.com/oraclesorg/deployment-playbooks/blob/master/bootnode.yml) for syncronization

