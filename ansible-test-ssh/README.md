# ansible-test-ssh

Check SSH credentials using Ansible and save successful host IPs.

## Files

- `hosts.ini`: target hosts and SSH credentials
- `playbook.yml`: checks SSH and writes successful IPs
- `ok_ips.txt`: output file generated after run

## Usage

1. Edit `hosts.ini` and set real values for `ansible_user` and `ansible_password`.
2. Run:

```bash
cd /home/ansible-test-ssh
ansible-playbook playbook.yml
```

## Result

- Console prints `OK - SSH success for <ip>` for each successful host.
- Successful IPs are stored in `ok_ips.txt`.
