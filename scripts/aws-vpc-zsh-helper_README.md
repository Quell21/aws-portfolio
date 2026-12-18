 ===== AWS VPC helpers =====

# List all VPCs
alias vpcs="aws ec2 describe-vpcs --query \"Vpcs[*].{ID:VpcId, CIDR:CidrBlock, State:State, Name:Tags[?Key=='Name']|[0].Value}\" --output table --no-cli-pager"

# Subnets: name, AZ, CIDR, auto-assign public IP
vpc-subnet() {
  aws ec2 describe-subnets \
    --filters "Name=vpc-id,Values=$1" \
    --query "Subnets[*].{Name:Tags[?Key=='Name']|[0].Value, ID:SubnetId, AZ:AvailabilityZone, CIDR:CidrBlock, PublicIP:MapPublicIpOnLaunch}" \
    --output table --no-cli-pager
}

# Route tables, their subnets and routes
vpc-routes() {
  aws ec2 describe-route-tables \
    --filters "Name=vpc-id,Values=$1" \
    --query "RouteTables[].{RouteTable:Tags[?Key=='Name']|[0].Value || RouteTableId, Subnets:Associations[].SubnetId | join(', ', @), Routes:Routes[].join(' -> ', [DestinationCidrBlock || DestinationPrefixListId || 'local', GatewayId || NatGatewayId || VpcPeeringConnectionId || 'local']) | join(' | ', @)}" \
    --output table --no-cli-pager
}

# Internet gateways attached to the VPC
vpc-igw() {
  aws ec2 describe-internet-gateways \
    --filters "Name=attachment.vpc-id,Values=$1" \
    --query "InternetGateways[*].InternetGatewayId" \
    --output table --no-cli-pager
}

# NAT gateways: ID, state, subnet
vpc-nat() {
  aws ec2 describe-nat-gateways \
    --filter "Name=vpc-id,Values=$1" \
    --query "NatGateways[*].[NatGatewayId,State,SubnetId]" \
    --output table --no-cli-pager
}

# Security groups and inbound rules
vpc-sg() {
  aws ec2 describe-security-groups \
    --filters "Name=vpc-id,Values=$1" \
    --query "SecurityGroups[].{Name:GroupName, ID:GroupId, InboundRules:IpPermissions[].join(' ', [to_string(FromPort || 'All'), 'from', (IpRanges[].CidrIp | join(',', @)) || (UserIdGroupPairs[].GroupId | join(',', @)) || 'any']) | join(' | ', @)}" \
    --output table --no-cli-pager
}

# Everything at once
vpc-inspect() {
  if [ -z "$1" ]; then
    echo "Usage: vpc-inspect <vpc-id>"
    return 1
  fi
  echo "=== SUBNETS ===";            vpc-subnet "$1"
  echo "\n=== INTERNET GATEWAYS ==="; vpc-igw "$1"
  echo "\n=== NAT GATEWAYS ===";      vpc-nat "$1"
  echo "\n=== ROUTE TABLES ===";      vpc-routes "$1"
  echo "\n=== SECURITY GROUPS ===";   vpc-sg "$1"
}

vpc-help() {
  echo "Custom AWS VPC Commands:"
  echo "  vpcs                  - List all VPCs"
  echo "  vpc-subnet <vpc-id>   - List subnets in a VPC"
  echo "  vpc-igw <vpc-id>      - List internet gateways"
  echo "  vpc-nat <vpc-id>      - List NAT gateways"
  echo "  vpc-routes <vpc-id>   - List route tables and routes"
  echo "  vpc-sg <vpc-id>       - List security groups and inbound rules"
  echo "  vpc-inspect <vpc-id>  - Run all checks above at once"
}
