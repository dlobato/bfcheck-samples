# batfish-review-samples

Sample networks from several vendors, checked on every pull request by
[batfish-review](https://github.com/dlobato/batfish-review), built on
[Batfish](https://github.com/batfish/batfish): bfcheck fails the pull request on
new mistakes, and bfdiff comments on what the change does to the network.

## Start with the pull requests

The [open pull requests](https://github.com/dlobato/batfish-review-samples/pulls) are
examples and are meant to stay open:

| Example | bfcheck | bfdiff |
|---|---|---|
| [Interface descriptions added](https://github.com/dlobato/batfish-review-samples/pull/1) | Passes: every line moved, nothing is reported as new | No change |
| [One wrong digit in a BGP neighbour address](https://github.com/dlobato/batfish-review-samples/pull/2) | Fails: the typo, and the session it breaks on a spine the change never touched | One session down, several routes left with one path instead of two |
| [Misspelled policy name on Junos](https://github.com/dlobato/batfish-review-samples/pull/3) | Fails: same rules, another vendor | No change: only bfcheck catches this one |
| [Customer AS number changed, on both ends](https://github.com/dlobato/batfish-review-samples/pull/4) | Fails: every line is valid and every session stays up, but traffic to the customer no longer arrives | Two leaves and the customer router lose routes |
| [Wrong AS number on one spine](https://github.com/dlobato/batfish-review-samples/pull/5) | Fails: 96 errors from one line, on the spine and all 24 leaves | The same 96 session ends in two lines; the leaves keep three of four paths, so hosts still reach each other |

bfdiff comments on the pull request when the change makes a difference to the
network.

## Networks

| Network | Devices | Shows | Source lab |
|---|---|---|---|
| [arista-evpn-mlag](networks/arista-evpn-mlag) | 6 EOS | EVPN fabric with an MLAG pair; shared addresses waived; flows that must and must not get through | `eos_evpn_type5_mlag` |
| [arista-evpn-large](networks/arista-evpn-large) | 28 EOS | EVPN fabric with 4 spines and 24 leaves, to show reports on a larger network | none, generated |
| [juniper-evpn](networks/juniper-evpn) | 6 Junos | Two existing errors, which do not block pull requests | `junos_evpn_type5` |
| [cisco-iosxr-mpls-vpn](networks/cisco-iosxr-mpls-vpn) | 5 IOS-XR, 4 IOS | MPLS VPN with overlapping customers; PE3 reuses PE2's BGP router ID | `cisco_xr_ios_vpnv4` |
| [cisco-nxos-evpn](networks/cisco-nxos-evpn) | 2 NX-OS | EVPN with L3 VNIs | `nxos_evpn_l3vni` |
| [cisco-ios-nxos-bgp](networks/cisco-ios-nxos-bgp) | IOS, NX-OS | BGP between two platforms | `ios_nxos_bgp_local_as` |
| [aruba-aoscx-static](networks/aruba-aoscx-static) | 2 AOS-CX | Static routing | `aoscx_static` |
| [nokia-sros-ospf](networks/nokia-sros-ospf) | 3 SR OS | Multi-area OSPF | `sros_ospf_multiarea` |
| [frr-datacenter-bgp](networks/frr-datacenter-bgp) | 5 FRR | BGP path selection | `frr_bgp_deterministic_med_datacenter` |
| [paloalto-nat](networks/paloalto-nat) | PAN-OS, 3 IOS | Firewall with NAT | `palo_alto_nat_1` |

Each folder has `configs/`, a `site.yml` with its settings and waivers, and the
cabling in `batfish/layer1_topology.json` where the source lab has one. To add a
network, add a folder; the workflow finds it.

## Run one yourself

```bash
docker run --rm -v "$PWD:/repo:ro" ghcr.io/dlobato/batfish-review bfcheck networks/juniper-evpn
```

To try another Batfish version, start the
[workflow](https://github.com/dlobato/batfish-review-samples/actions/workflows/check.yml)
by hand with a different image.

## Credits

The configs, other than the generated `arista-evpn-large`, come from
[batfish/lab-validation](https://github.com/batfish/lab-validation), under
[Apache-2.0](LICENSE). Changes made here: files renamed, and lines with
passwords, password hashes and SNMP keys removed. They are lab configs, not
templates for production.
