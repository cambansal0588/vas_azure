# Category: Networking

---

### NET-01 — Hub-and-Spoke Network Topology
**Severity**: Critical
**Description**:
All Azure landing zone virtual networks must be connected to a centralised hub VNet deployed in the dedicated Connectivity subscription. No workload VNet may have direct internet egress or peer directly to another workload VNet without traversing the hub.
**Guidance**:
- Deploy a hub VNet (or Azure Virtual WAN for multi-region) in the Connectivity subscription under the Platform management group
- All landing zone (spoke) VNets must peer to the hub using VNet peering with `UseRemoteGateways` enabled
- Hub must host: Azure Firewall Premium, VPN/ExpressRoute Gateways, Azure Bastion, Private DNS Zones
- Force all internet-bound traffic from spokes through Azure Firewall (UDR with default route `0.0.0.0/0` pointing to Firewall private IP)
- Spoke VNets must not be peered to each other directly — all cross-spoke communication routes via hub
- For multi-region deployments, prefer Azure Virtual WAN (Standard tier) over manual hub VNet peering
- Apply Azure Policy to deny creation of VNets with public IP-enabled subnets outside the Connectivity subscription (except Online management group)
**Evidence Requirements**:
- Network topology diagram showing hub-and-spoke architecture with all spoke peerings
- VNet peering configuration screenshot confirming UseRemoteGateways and traffic forwarding enabled
- Route table (UDR) screenshot for a representative spoke subnet showing default route to Azure Firewall
- Azure Policy assignment confirming spoke VNets cannot bypass the hub
**Tags**: networking, hub-spoke, vnet-peering, connectivity, topology

---

### NET-02 — Azure Firewall Premium for Traffic Inspection
**Severity**: Critical
**Description**:
Azure Firewall Premium must be deployed in the hub Connectivity subscription and configured to inspect all East-West (landing zone to landing zone) and North-South (landing zone to internet, internet to landing zone) traffic. All traffic flows must be logged.
**Guidance**:
- Deploy Azure Firewall Premium (not Standard) in the hub VNet — Premium is required for IDPS, TLS inspection, and URL filtering
- Enable IDPS (Intrusion Detection and Prevention System) in Alert and Deny mode for production
- Enable TLS inspection for outbound internet traffic (requires a CA certificate in Key Vault)
- Create a centralised Azure Firewall Policy managed by the platform team; workload teams submit rule change requests via a defined process
- Structure Firewall Policy with rule collection groups: (1) Platform rules, (2) Workload-specific rules, (3) Default deny-all
- Log all firewall events to the central Log Analytics workspace — enable AzureFirewallApplicationRule, AzureFirewallNetworkRule, AzureFirewallDnsProxy diagnostic categories
- Review Firewall logs via Azure Monitor Workbooks or Sentinel queries weekly
**Evidence Requirements**:
- Azure Firewall SKU screenshot confirming Premium tier deployed
- Firewall Policy screenshot showing IDPS mode set to Alert and Deny
- Firewall diagnostic settings screenshot confirming all log categories stream to Log Analytics
- Sample of firewall rule collection groups showing platform vs. workload rule separation
- Log Analytics query confirming firewall logs are actively ingesting
**Tags**: networking, azure-firewall, idps, firewall-policy, tls-inspection, hub

---

### NET-03 — Private Endpoints for PaaS Services
**Severity**: Critical
**Description**:
All PaaS services deployed in corporate (internal) landing zones must be accessible exclusively via Azure Private Endpoints. Public network access must be disabled on all PaaS services in Corp landing zones via Azure Policy.
**Guidance**:
- Deploy Private Endpoints for all applicable PaaS services: Azure Storage, Azure SQL, Azure Key Vault, Azure Service Bus, Azure Event Hub, Azure Container Registry, Azure Cognitive Services, Azure Monitor, etc.
- Disable public network access on all PaaS resources in Corp landing zones — enforce via Azure Policy (Deny effect)
- Connect Private Endpoints to the centralised Private DNS Zones in the Connectivity subscription (do not create local DNS zones in workload subscriptions)
- Ensure DNS resolution flows from spoke VNet → hub DNS forwarder → Private DNS Zone (no split-brain DNS)
- For services in the Online management group (public-facing), assess whether Private Endpoint is still applicable for backend components
- Use Azure Resource Graph to query for PaaS resources with `publicNetworkAccess = Enabled` as a compliance check
**Evidence Requirements**:
- Azure Policy compliance report showing Deny policy for public network access on PaaS resources
- Private Endpoint deployment evidence for at minimum: Key Vault, Storage Account, Azure SQL (or equivalent used)
- Private DNS Zone screenshot in Connectivity subscription showing A-records for Private Endpoints
- Azure Resource Graph query result confirming zero PaaS resources with public access enabled in Corp LZs
**Tags**: networking, private-endpoints, paas, private-dns, public-access-disabled

---

### NET-04 — Network Segmentation — NSGs and Application Security Groups
**Severity**: High
**Description**:
Network Security Groups must be applied to every subnet in every landing zone VNet. Application Security Groups must be used for workload-level rule management. Virtual Network Flow Logs must be enabled for all production VNets.
**Guidance**:
- Apply NSGs to every subnet — no subnet may exist without an NSG attached
- NSG rules must follow least-privilege: deny by default, allow only required traffic flows
- Use Application Security Groups (ASGs) to group VMs by role (e.g., WebTier, AppTier, DBTier) and reference ASGs in NSG rules instead of individual IP addresses
- Enable Virtual Network Flow Logs (not NSG Flow Logs — NSG flow logs are being retired September 2027) on all production VNets
- Stream Flow Log data to the central Log Analytics workspace and enable Traffic Analytics
- Review Traffic Analytics weekly for unexpected traffic patterns, top talkers, and blocked flows
- Do not allow NSG rules with source `0.0.0.0/0` (any internet) to any port other than 80/443 on explicitly internet-facing subnets
**Evidence Requirements**:
- Azure Policy compliance report confirming all subnets have NSGs attached
- Sample NSG rule set for a production workload demonstrating ASG usage and deny-by-default posture
- VNet Flow Log configuration screenshot confirming enabled on all production VNets
- Traffic Analytics dashboard screenshot showing active data ingestion
**Tags**: networking, nsg, asg, flow-logs, traffic-analytics, segmentation

---

### NET-05 — Azure Bastion and No Public IPs on VMs
**Severity**: Critical
**Description**:
All administrative access to Azure Virtual Machines must be performed via Azure Bastion. No VM in a corporate landing zone may have a public IP address. Direct RDP (3389) and SSH (22) access from the internet must be blocked.
**Guidance**:
- Deploy Azure Bastion Standard tier in the hub VNet's `AzureBastionSubnet` (minimum /26 subnet)
- Apply Azure Policy (Deny) to block public IP address assignment to VMs in Corp and Platform management groups
- Remove all existing public IPs from VMs in Corp landing zones; replace with Bastion access
- Configure NSGs to block inbound RDP and SSH from internet source on all VM subnets — even if no public IP is present (defence in depth)
- Enable Bastion Shareable Links and Session Recording (Bastion Standard) for privileged access audit trails
- For just-in-time VM access scenarios, use Microsoft Defender for Cloud JIT VM access as an additional control
**Evidence Requirements**:
- Azure Bastion deployment screenshot in the Connectivity subscription hub VNet
- Azure Policy compliance report showing zero VMs with public IPs in Corp landing zones
- NSG screenshot confirming RDP/SSH inbound from internet is blocked
- Bastion session log screenshot confirming audit trail of administrative sessions
**Tags**: networking, bastion, public-ip, rdp, ssh, vm-access, jit

---

### NET-06 — Hybrid Connectivity — ExpressRoute and VPN
**Severity**: High
**Description**:
On-premises to Azure connectivity must be established via Azure ExpressRoute as the primary circuit, with a VPN Gateway as a failover path. Both must terminate in the Connectivity subscription hub. Hybrid connectivity must be tested for failover annually.
**Guidance**:
- Deploy ExpressRoute Gateway and VPN Gateway in the GatewaySubnet of the hub VNet (Connectivity subscription)
- For high availability, use ExpressRoute with dual circuits from different peering locations
- Configure BGP route filtering to control which on-premises prefixes are advertised into Azure and vice versa
- Do not advertise a default route from on-premises unless forced tunnelling is a business requirement; if forced tunnelling is used, configure explicit internet breakout exemptions for Azure services
- Configure VPN Gateway in Active-Active mode for resiliency
- Do not use overlapping IP address ranges between on-premises, production, and DR networks
- Test failover from ExpressRoute to VPN at minimum annually and document results
**Evidence Requirements**:
- ExpressRoute circuit and VPN Gateway configuration screenshot in Connectivity subscription
- BGP route advertisement screenshot showing controlled prefix filtering
- VPN Gateway Active-Active configuration screenshot
- Annual failover test report documenting test date, duration, and result
- Network topology diagram showing hybrid connectivity paths
**Tags**: networking, expressroute, vpn, hybrid-connectivity, bgp, failover

---

### NET-07 — Web Application Firewall (WAF) for Public Endpoints
**Severity**: High
**Description**:
All internet-facing web applications must be published behind an Azure Web Application Firewall in Prevention mode. No web application may be directly internet-exposed without WAF protection.
**Guidance**:
- Use Azure Application Gateway with WAF v2 for regional web application publishing
- Use Azure Front Door with WAF for global multi-region or CDN-distributed applications
- Set WAF mode to Prevention (not Detection) in all production environments
- Apply the OWASP Core Rule Set (CRS) 3.2 as the baseline ruleset
- Create custom WAF rules for known application-specific threats (e.g., IP allowlisting for admin paths)
- Enable WAF diagnostic logs and stream to central Log Analytics workspace
- Review WAF logs weekly for false positives and tune exclusions; do not disable rules without documented justification
- Combine WAF with Azure DDoS Protection Standard for comprehensive Layer 3–7 protection
**Evidence Requirements**:
- Application Gateway or Front Door WAF policy screenshot showing Prevention mode enabled
- WAF OWASP CRS version screenshot confirming CRS 3.2 or later
- WAF diagnostic settings screenshot confirming logs stream to Log Analytics
- Sample of custom WAF rules with business justification
- WAF log review evidence (e.g., Log Analytics query result showing recent WAF events)
**Tags**: networking, waf, application-gateway, front-door, owasp, prevention-mode

---

### NET-08 — Centralised Private DNS Management
**Severity**: Critical
**Description**:
All Azure Private DNS Zones must be created and managed exclusively in the Connectivity subscription. Spoke VNets must resolve Private Endpoint DNS via the hub DNS forwarder. No local Private DNS Zones may be created in workload subscriptions.
**Guidance**:
- Create all Azure Private DNS Zones (e.g., `privatelink.blob.core.windows.net`, `privatelink.vaultcore.azure.net`) in a dedicated resource group within the Connectivity subscription
- Link all Private DNS Zones to the hub VNet
- Configure an Azure DNS Private Resolver or custom DNS forwarder VM in the hub to forward `privatelink.*` queries to Azure DNS (168.63.129.16)
- All spoke VNets must use the hub DNS forwarder IP as their custom DNS server — not Azure default DNS (168.63.129.16 directly)
- Apply Azure Policy (Deny) to prevent creation of Private DNS Zones in workload/landing zone subscriptions
- Automate Private DNS Zone record creation when Private Endpoints are deployed using `DeployIfNotExists` policy with DNS A-record registration
**Evidence Requirements**:
- Private DNS Zone list screenshot showing all zones created in the Connectivity subscription resource group
- DNS Private Resolver or DNS forwarder VM configuration screenshot
- Spoke VNet DNS server configuration screenshot showing hub forwarder IP (not 168.63.129.16 directly)
- Azure Policy assignment screenshot showing denial of Private DNS Zone creation in workload subscriptions
- nslookup or dig test result confirming a private endpoint resolves to a private IP (not public IP) from a spoke VM
**Tags**: networking, private-dns, dns-forwarder, private-endpoints, split-brain-dns, connectivity
