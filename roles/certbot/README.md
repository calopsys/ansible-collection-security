# Certbot Role

This Ansible role installs and configures certbot on Debian systems. It also deploys a systemd timer that renews the certificates.

## Usage

### Issue a certificate

```yaml
- name: "Issue a certificate."
  ansible.builtin.import_role:
    name: calopsys.security.certbot
  vars:
    calopsys_certbot_certificates:
      - name: "example"
        config_template: "example.ini.j2"
        state: "issued"
```

### Use the DNS challenge

```yaml
- name: "Issue a certificate with the DNS challenge."
  ansible.builtin.import_role:
    name: calopsys.security.certbot
  vars:
    calopsys_certbot_renew_timer_interval: "1w"
    calopsys_certbot_certificates:
      - name: "example"
        config_template: "example.ini.j2"
        dns_pip_provider: "certbot-dns-scaleway"
        dns_auth_template: "dns_scaleway.ini.j2"
        state: "issued"
```

## Variables

See `REFERENCE.md` for complete variable documentation.

## Testing

Run molecule tests:
```bash
make molecule role=certbot
```
