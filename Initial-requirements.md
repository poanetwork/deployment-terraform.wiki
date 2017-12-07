Terraform scripts will create:
- test infrastructure
- production infrastructure for new networks

Terraform script should include:

a. two [bootnodes](https://github.com/oraclesorg/deployment-playbooks/blob/master/bootnode.yml) for RPC in two regions, e.g., us-east-1, us-west-1
b. one load balancer with two bootnodes for RPC included
c. one [mining](https://github.com/oraclesorg/deployment-playbooks/blob/master/mining.yml) node 
d. one [owner](https://github.com/oraclesorg/deployment-playbooks/blob/master/owner.yml) node
e. two [bootnodes](https://github.com/oraclesorg/deployment-playbooks/blob/master/bootnode.yml) for blockchain sync

Network requirements:
- RPC boot nodes (a) should not be open for external connection directly
- Owner node (d) should not be open for external connection. It should communicate only with one RPC node (a)
- Mining node (c) will be open for external connections
- Two bootnodes (e) should be open for external connections

For test network, deployment instances should be t2.medium 


