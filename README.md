# homelab

A homelab for learning networking, systems administation, and cybersecurity 

## Goals
- Learn by building, breaking and defending real infrastructure 
- Document everything, including what went wrong 

## Hardware 
| Device | Role |
|--------|------|
| Lenovo M900 #1 | Proxmox hypervisor (lab VMs) |
| Lenovo M900 #2 | Media/services (Jellyfin, *arr, Immich) |
| Cisco switch | Core switching / VLANs |

## Roadmap
- [x] Repo setup
- [ ] Network diagram (current state)
- [ ] Network fundamentals + Wireshark captures
- [ ] VLAN segmentation + firewall (OPNsense)
- [ ] Server hardening
- [ ] Wazuh SIEM + Suricata IDS
- [ ] Offensive lab + purple team write-ups

## Repo structure
- `network/` - switch configs, VLAN plan, firewall rules
- `proxmox/` - VM notes and setup
- `security/` - hardening, detections, monitoring
- `writeups/` - project and lab write-ups
- `diagrams/` - network and architecture diagrams
- `services/` - service configs (sanitized)

## Lessons learned
See [writeups/](writeups/) for what broke and how I fixed it.
