---
title: "Flags and Environment Variables"
weight: 33
description: >
  kube-vip flag and environment variable reference
---

## Flags

These flags are typically used in the kube-vip manifest generation process.

| Category            | Flag<div style="width:190px">property</div>              | Usage                                                              | Notes                                            |
| ------------------- | ---------------------- | --------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| **Troubleshooting** |                        |                                                                       |                                                                                 |
|                     | `--log`                | default 4                                                             | Set to `-4` for debugging logs                                                  |
|                     | `--logFormat`          | `text` or `json` (default `text`)                                       | Log output format                                                               |
|                     | `--logTimestampFormat` | `rfc3339` or `unix-ms` (default `rfc3339`)                               | Timestamp format for JSON logs                                                  |
|                     | `--healthCheckPort`    | default 0 (disabled)                                                  | If set to non-zero (> 1024), the port that the healthcheck will listen on       |
| **Mode**            |                        |                                                                       |                                                                                 |
|                     | `--arp`                | Enables ARP broadcasts from Leader                                    |                                                                                 |
|                     | `--bgp`                | Enables BGP peering from kube-vip                                     |                                                                                 |
|                     | `--table`              | Enables routing entries to be created                                 |                                                                                 |
|                     | `--wireguard`          | Enables services to be exposed over Wireguard                         |                                                                                 |
| **Features**        |                        |                                                                       |                                                                                 |
|                     | `--controlplane`       | Enables kube-vip control plane functionality                          |                                                                                 |
|                     | `--services`           | Enables kube-vip to watch services of type `LoadBalancer`             |                                                                                 |
|                     | `--enableEndpointSlices`  | Enables use of `EndopintSlices` instead of `Endpoints`             |                                                                                 |
| **Instance**        |                        |                                                                       |                                                                                 |
|                     | `--instanceName`       | default `""`                                                          | Unique instance name; currently used to isolate nftables egress tables          |
| **VIP Config**      |                        |                                                                       |                                                                                 |
|                     | `--vip`                | `<IP Address>`                                                        | (deprecated)                                                                    |
|                     | `--address`            | `<IP Address>` or `<DNS name>`                                        |                                                                                 |
|                     | `--dnsMode`            | Dns lookup mode for address when the dns name is provided             | This will set the mode for the  DSN lookup (first, ipv4, ipv6, dual)            |
|                     | `--ddns`               | Enables DDNS support                                                  | Requires `--address` is used and set to FQDN                                    |
|                     | `--dhcpMode`           | Mode DHCP resolving will use to obtain IP addresses (ipv4, ipv6, dual)|                                                                                 |
|                     | `--interface`          | Linux interface on the node                                           |                                                                                 |
|                     | `--leaderElection`     | Enables Kubernetes LeaderElection                                     | Used by ARP, as only the leader can broadcast                                   |
|                     | `--vipSubnet`          | `32,128` in ARP mode you could use (`auto,auto`)                      | Used when advertising in any mode                                               |
|                     | `--enableLoadBalancer` | Enables IPVS load balancer                                            | kube-vip ≥ 0.4.0                                                                |
|                     | `--lbPort`             | 6443                                                                  | The port that the api server will load-balanced on                              |
|                     | `--lbForwardingMethod` | Select the forwarding method (default local)                          | The IPVS forwarding method (local, masquerade, tunnel, directroute, bypass)     |
| **Services**        |                        |                                                                       |                                                                                 |
|                     | `--servicesInterface`  | ""                                                                    | (Optional) different interface to bind services too                             |
|                     | `--servicesElection`   | false                                                                 | Enables a leadership Election for each Service, allowing them to be distributed |
|                     | `--onlyAllowTrafficServicePorts`    | false                                                    | Only allow traffic to service ports, others will be dropped                     |
| **Kubernetes**      |                        |                                                                       |                                                                                 |
|                     | `--inCluster`          | Required for kube-vip as DaemonSet.                                   |  Runs kube-vip with a ServiceAccount called kube-vip.                           |
|                     | `--taint`              | Required for kube-vip as DaemonSet.                                   |  Adds node affinity rules forcing kube-vip Pods to run on control plane.        |
|                     | `--k8sConfigPath`      | default `/etc/kubernetes/admin.conf`                                  |  Path to the configuration file used with the Kubernetes client                 |
| **LeaderElection**  |                        |                                                                       |                                                                                 |
|                     | `--leaseDuration`      | default 15                                                            | Seconds a lease is held for                                                     |
|                     | `--leaseRenewDuration` | default 10                                                            | Seconds a leader can attempt to renew the lease                                 |
|                     | `--leaseRetry`         | default 2                                                             | Number of times the leader will hold the lease for                              |
|                     | `--namespace`          | "kube-vip"                                                            | The namespace where the lease will reside                                       |
| **ARP**             |                        |                                                                       |                                                                                 |
|                     | `--enableNodeLabeling` | false                                                                 | Enable leader node labeling with `kube-vip.io/has-ip=<VIP address>`             |
|                     | `--preserveVipOnLeadershipLoss` | false                                                        | Preserve VIP on interface when losing leadership (ARP mode only)                |
| **BGP**             |                        |                                                                       |                                                                                 |
|                     | `--bgpRouterID`        | `<IP Address>`                                                        | Typically the address of the local node                                         |
|                     | `--localAS`            | default 65000                                                         | The AS we peer from                                                             |
|                     | `--bgppeers`           | `<address:AS:password:multihop>`                                      | Comma separated list of BGP peers                                               |
|                     | `--peerAddress`        | `<IP Address>`                                                        | Address of a single BGP Peer                                                    |
|                     | `--peerAS`             | default 65000                                                         | AS of a single BGP Peer                                                         |
|                     | `--peerPass`           | ""                                                                    | Password to work with a single BGP Peer                                         |
|                     | `--multiHop`           | Enables eBGP MultiHop                                                 | Enable multiHop with a single BGP Peer                                          |
|                     | `--sourceif`           | Source Interface                                                      | Determines which interface BGP should peer _from_                               |
|                     | `--sourceip`           | Source Address                                                        | Determines which IP address BGP should peer _from_                              |
|                     | `--annotations`        | `<provider string>`                                                   | Startup will be paused until the node annotations contain the BGP configuration |
| **BGP Health Check**|                        |                                                                       | [Details](/docs/usage/bgp-health-check/)                                        |
|                     | `--controlPlaneHealthCheckAddress` | URL to poll (e.g. `https://localhost:6443/livez`)       | Empty disables the health check                                                 |
|                     | `--controlPlaneHealthCheckPeriodSeconds` | default 5                                          | Seconds between health checks                                                   |
|                     | `--controlPlaneHealthCheckTimeoutSeconds` | default 3                                         | Timeout per health check request                                                |
|                     | `--controlPlaneHealthCheckFailureThreshold` | default 3                                      | Consecutive failures before BGP route withdrawal                                |
|                     | `--controlPlaneHealthCheckCAPath` | Path to CA cert for HTTPS verification                     | Required when using HTTPS with a private CA                                     |
| **Equinix Metal**   |                        |                                                                       | (May be deprecated)                                                             |
|                     | `--metal`              | Enables Equinix Metal API calls                                       |                                                                                 |
|                     | `--metalKey`           | Equinix Metal API token                                               |                                                                                 |
|                     | `--metalProject`       | Equinix Metal Project (Name)                                          |                                                                                 |
|                     | `--metalProjectID`     | Equinix Metal Project (UUID)                                          |                                                                                 |
|                     | `--provider-config`    | Path to the Equinix Metal provider configuration                      | Requires the Equinix Metal CCM                                                  |
| **Prometheus**      |                        |                                                                       |                                                                                 |
|                     | `--prometheusHTTPServer` | Default `:2112`                                                     | Host and port for the Prometheus metrics HTTP server. Set to `""` to disable.   |

## Environment Variables

These environment variables are usually part of a kube-vip manifest and used when running the kube-vip Pod.

More environment variables can be read through the `pkg/kubevip/config_envvar.go` file.

{{< tip "warning" >}}
For `manager` and `service`, explicitly set flags take precedence, followed by environment variables and the configuration file. When generating a manifest, environment variables take precedence over flags.
{{< /tip >}}


| Category            | Environment Variable <div style="width:190px">property</div> | Usage                                                                           | Notes                                                                           |
| ------------------- | --------------------- |---------------------------------------------------------------------------------| ------------------------------------------------------------------------------- |
| **Troubleshooting** |                       |                                                                                 |                                                                                 |
|                     | `vip_loglevel`        | default 4                                                                       | Set to `-4` for debugging logs                                                  |
|                     | `vip_logformat`       | `text` or `json` (default `text`)                                                 | Log output format                                                               |
|                     | `vip_logtimestampformat` | `rfc3339` or `unix-ms` (default `rfc3339`)                                     | Timestamp format for JSON logs                                                  |
|                     | `health_check_port`   | default 0 (disabled)                                                            | If set to non-zero (> 1024), the port that the healthcheck will listen on       |
| **Mode**            |                       |                                                                                 |                                                                                 |
|                     | `cp_enable`           | Enables kube-vip control plane functionality                                    |                                                                                 |
|                     | `svc_enable`          | Enables kube-vip to watch Services of type `LoadBalancer`                       |                                                                                 |
| **Instance**        |                       |                                                                                 |                                                                                 |
|                     | `instance_name`       | default `""`                                                                    | Unique instance name; currently used to isolate nftables egress tables          |
| **VIP Config**      |                       |                                                                                 |                                                                                 |
|                     | `vip_arp`             | Enables ARP broadcasts from Leader                                              |                                                                                 |
|                     | `bgp_enable`          | Enables BGP peering from kube-vip                                               |                                                                                 |
|                     | `vip_address`         | `<IP Address>`                                                                  | (deprecated)                                                                    |
|                     | `address`             | `<IP Address>` or `<DNS name>`                                                  |                                                                                 |
|                     | `dns_mode`            | Select the dns resolve method                                                   | The DSN lookup method (first, ipv4, ipv6, dual)                                 |
|                     | `dhcp_mode`           | Select the DHCP resolve method                                                  | The DHCP addresses to obtain (ipv4, ipv6, dual)                                 |
|                     | `vip_ddns`            | Boolean. Enables Dynamic DNS support.                                           | Requires `vip_address` is set to FQDN                                           |
|                     | `vip_interface`       | `<linux interface>`                                                             |                                                                                 |
|                     | `vip_leaderelection`  | Enables Kubernetes LeaderElection                                               | Used by ARP & BGP, as only the leader can broadcast                                   |
|                     | `vip_subnet`          | Detected at runtime: Tuple for IPv4,IPv6 (e.g. `32,128` or `auto,auto`)         | Used when advertising in any mode                |
|                     | `lb_enable`           | Enables IPVS LoadBalancer                                                       | kube-vip ≥ 0.4.0. Adds nodes to the IPVS load balancer                        |
|                     | `lb_port`             | 6443                                                                            | The IPVS port that will be used to load-balance control plane requests          |
|                     | `lb_fwdmethod`        | Select the forwarding method (default local)                                    | The IPVS forwarding method (local, masquerade, tunnel, directroute, bypass)          |
| **Services**        |                       |                                                                                 |                                                                                 |
|                     | `vip_servicesinterface` | ""                                                                              | Defines an optional different interface to bind                                 |
|                     | `svc_election`        | Enables a leadership Election for each Service, allowing them to be distributed |                                                             |
|                     | `enable_service_security` | Boolean. Enable service security feature, defaults false                        | Restrict traffic to only service ports                 |
| **Kubernetes**      |                       |                                                                                 |                                                                                 |
|                     | `k8s_config_file`     | default `/etc/kubernetes/admin.conf`                                            | Path to the configuration file used with the Kubernetes client                  |
| **LeaderElection**  |                       |                                                                                 |                                                                                 |
|                     | `vip_leaseduration`   | default 15                                                                      | Seconds a lease is held for                                                     |
|                     | `vip_renewdeadline`   | default 10                                                                      | Seconds a leader can attempt to renew the lease                                 |
|                     | `vip_retryperiod`     | default 2                                                                       | Number of times the leader will hold the lease for                              |
|                     | `cp_namespace`        | "kube-vip"                                                                      | The namespace where the lease will reside                                       |
|                     | `egress_podcidr`      | "10.0.0.0/16"                                                                   | The CIDR range where pods will be allocated and IP address                      |
|                     | `egress_servicecidr`  | "10.96.0.0/12"                                                                  | The CIDR range where services will be allocated and IP address                  |
| **ARP**             |                       |                                                                                 |                                                                                 |
|                     | `enable_node_labeling` | false                                                                          | Enable leader node labeling with `kube-vip.io/has-ip=<VIP address>`             |
|                     | `vip_preserve_on_leadership_loss` | false                                                               | Preserve VIP on interface when losing leadership (ARP mode only)                |
|                     | `vip_arpRate`         | default 3000                                                                    | Interval in milliseconds between gARP broadcasts. Values below 500ms are ignored and reset to 3000 |
| **BGP**             |                       |                                                                                 |                                                                                 |
|                     | `bgp_routerid`        | `<IP Address>`                                                                  | Typically the address of the local node                                         |
|                     | `bgp_routerinterface` | Interface name                                                                  | Used to associate the `routerID` with the control plane's interface.            |
|                     | `bgp_as`              | default 65000                                                                   | The AS we peer from                                                             |
|                     | `bgp_peers`           | `<address:AS:password:multihop>`                                                | Comma separated list of BGP peers                                               |
|                     | `bgp_peeraddress`     | `<IP Address>`                                                                  | Address of a single BGP Peer                                                    |
|                     | `bgp_peeras`          | default 65000                                                                   | AS of a single BGP Peer                                                         |
|                     | `bgp_peerpass`        | ""                                                                              | Password to work with a single BGP Peer                                         |
|                     | `bgp_multihop`        | Enables eBGP MultiHop                                                           | Enable multiHop with a single BGP Peer                                          |
|                     | `bgp_sourceif`        | Source Interface                                                                | Determines which interface BGP should peer _from_                               |
|                     | `bgp_sourceip`        | Source Address                                                                  | Determines which IP address BGP should peer _from_                              |
|                     | `annotations`         | `<provider string>`                                                             | Startup will be paused until the node annotations contain the BGP configuration |
| **BGP Health Check**|                       |                                                                                 | [Details](/docs/usage/bgp-health-check/)                                        |
|                     | `control_plane_health_check_address` | URL to poll (e.g. `https://localhost:6443/livez`)                    | Empty disables the health check                                                 |
|                     | `control_plane_health_check_period_seconds` | default 5                                                     | Seconds between health checks                                                   |
|                     | `control_plane_health_check_timeout_seconds` | default 3                                                    | Timeout per health check request                                                |
|                     | `control_plane_health_check_failure_threshold` | default 3                                                  | Consecutive failures before BGP route withdrawal                                |
|                     | `control_plane_health_check_ca_path` | Path to CA cert for HTTPS verification                               | Required when using HTTPS with a private CA                                     |
| **Egress**          |                       |                                                                                 |                                                                                 |
|                     | `EGRESS_CLEAN`        | Cleans leftover egress rules and the configured nftables tables at startup      |                                                                                 |
|                     | `egress_withnftables` | Uses nftables instead of iptables                                               |                                                                                 |
| **Prometheus**      |                       |                                                                                 |                                                                                 |
|                     | `prometheus_server`   | Default `:2112`                                                                 | Host and port for the Prometheus metrics HTTP server. Set to `""` to disable.   |

## JSON logging

Starting with kube-vip v1.3.2, `manager` and `service` can write JSON logs to stderr, one object per line. In the file passed to `--config-file`, set `logFormat: json` and optionally `logTimestampFormat: unix-ms` for integer Unix milliseconds.
