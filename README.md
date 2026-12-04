cesnet.firewall
======================

Ansible Galaxy role [cesnet.firewall](https://galaxy.ansible.com/cesnet/firewall) 
that installs iptables firewall on Debian prepared for rules for Docker.

The role creates a systemd service named "iptables" for applying rules and enables it for reboots.
Apply rules from /etc/iptables with:
```bash
systemctl restart iptables
```

Role Variables
--------------
- firewall_do_install - installs iptables-legacy and selects them as the default iptables alternative
- firewall_do_config - creates files with rules and applies them
- firewall_open_ssh_ports - predefined rules for accepting ssh only from networks of MUNI,CESNET,ZCU 
- firewall_open_tcp_ports - empty set, define as in the example below 
- firewall_docker_rules - empty set, one rule per port can be defined for restricting access to Docker containers
- firewall_manage_docker_rules - boolean flag, default is true if firewall_docker_rules is not empty, false otherwise
- firewall_additional_iptables_rules - additional iptables rules in the iptables-save format. Add a flush rule if modifying chains other than INPUT and DOCKER-USER.
- firewall_additional_ip6tables_rules - ip6tables version of firewall_additional_iptables_rules

Example Playbook
----------------
```yaml
- hosts: all
  roles:
    - role: cesnet.firewall
      vars:
        firewall_open_ssh_ports:
          - { port: "ssh", ipv4: "147.251.0.0/16", comment: "accept ssh from MUNI" }
          - { port: "ssh", ipv6: "2001:718:801::/48", comment: "accept ssh from MUNI" } 
        firewall_open_tcp_ports:
          - { port: 25, ipv4: "147.251.0.0/16", comment: "accept SMTP from MUNI" }
          - { port: 80, comment: "accept http" }
          - { port: 443, comment: "accept https" }
          - { port: 636, comment: "accept ldaps" }
        firewall_docker_rules:
          - port: 443
            only:
              - { ipv4: "147.251.0.0/16", comment: "https only from MUNI" }
              - { ipv6: "2001:718:801::/48", comment: "https only from MUNI" }
        firewall_additional_iptables_rules:
          - "-F OUTPUT"
          - "-A OUTPUT -d example.com -m comment --comment example.com -j REJECT"
        firewall_additional_ip6tables_rules:
          - "-F OUTPUT"
          - "-A OUTPUT -d example.com -m comment --comment example.com -j REJECT" 
```

Docker compatibility
------
TCP ports exported from Docker containers are exposed in the FORWARD chain which
is processed before INPUT chain, so the firewall rules from the INPUT chain do not apply to containers,
see [Docker and iptables](https://docs.docker.com/network/iptables/).

You can put rules into the chain DOCKER-USER for rejecting packets before they reach the chain DOCKER.

If you want to restrict access to a port 443 exported from a container in both IPv4 and IPv6,
do it like this:
```yaml
    - role: cesnet.firewall
      vars:
        firewall_manage_docker_rules: true
        firewall_docker_rules:
          - port: 443
            only:
              - { ipv4: "147.251.0.0/16", comment: "HTTPS from MUNI"}
              - { ipv6: "2001:718:801::/48", comment: "HTTPS from MUNI"}
```