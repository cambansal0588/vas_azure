# Category: Networking

## NET-01 — Network Segmentation
**Severity**: Critical
**Description**: All Azure workloads must be deployed in segmented Virtual Networks. Direct internet exposure of internal resources is prohibited.
**Guidance**:
- Deploy workloads in spoke VNets connected to a hub via VNet peering or Azure Virtual WAN
- Use Network Security Groups (NSGs) on every subnet
- Isolate production, development, and shared services into separate VNets
- Do not deploy resources with public IPs unless explicitly required and approved
**Evidence**:
- VNet topology diagram
- NSG rule export for all production subnets
- List of resources with public IPs and documented justification
**Tags**: networking,vnet,segmentation,nsg

## NET-02 — Azure Firewall and Egress Control
**Severity**: Critical
**Description**: All outbound internet traffic must be routed through Azure Firewall or equivalent network virtual appliance for inspection and logging.
**Guidance**:
- Deploy Azure Firewall in the hub VNet
- Route all spoke VNet egress traffic through the firewall via UDRs
- Enable IDPS (Intrusion Detection and Prevention System) in Alert+Deny mode
- Log all firewall activity to Log Analytics
**Evidence**:
- Azure Firewall policy configuration export
- UDR route tables showing 0.0.0.0/0 routed to firewall
- Firewall diagnostic logs enabled screenshot
**Tags**: networking,firewall,egress,idps

## NET-03 — Private Endpoints
**Severity**: High
**Description**: PaaS services (Storage, Key Vault, SQL, etc.) must be accessed via Private Endpoints. Public endpoint access must be disabled.
**Guidance**:
- Enable Private Endpoints for all PaaS services used in production
- Disable public network access on all PaaS services after private endpoint configuration
- Use Private DNS Zones for name resolution
- Review and disable public endpoints on all existing services
**Evidence**:
- Private endpoint configuration per service
- Screenshot showing public access disabled on PaaS resources
- Private DNS Zone configuration
**Tags**: networking,private-endpoint,paas

## NET-04 — DDoS Protection
**Severity**: High
**Description**: Azure DDoS Network Protection must be enabled for all production Virtual Networks with public-facing resources.
**Guidance**:
- Enable Azure DDoS Network Protection on production hub VNet
- Configure DDoS alerts in Azure Monitor
- Document public IP addresses protected
- Review DDoS protection plan coverage annually
**Evidence**:
- DDoS Network Protection plan configuration
- List of protected public IPs
- Alert configuration screenshot
**Tags**: networking,ddos,protection

## NET-05 — DNS Security
**Severity**: Medium
**Description**: Azure Private DNS Zones must be used for internal name resolution. External DNS must be managed through Azure DNS or approved external provider.
**Guidance**:
- Use Azure Private DNS Zones for all private endpoint resolution
- Link Private DNS Zones to all spoke VNets
- Do not use custom DNS servers that bypass Azure DNS unless justified
- Enable DNS logging for security monitoring
**Evidence**:
- Private DNS Zone configuration and VNet links
- DNS resolver configuration
- DNS query logging enabled confirmation
**Tags**: networking,dns,private-dns
