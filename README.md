# Python-IP-Allowlist-Automation

**Type:** Google Cybersecurity Professional Certificate lab, rebuilt and documented

**Skills:** Python, file handling, lists and loops, access control automation

## Scenario

A healthcare organization maintains an allow list of IP addresses permitted to access a restricted subnetwork. Several employees have left the organization, so their IP addresses must be removed from the allow list to revoke access.

Manual editing is slow and error-prone. This Python script automates the removal.

## How It Works

1. Defines `remove_list`, the IP addresses whose access has been revoked.
2. Opens `allow_list.txt` and reads its contents.
3. Uses `.split()` to convert the text into a list of IP addresses.
4. Loops through a copy of the list and removes any address found in `remove_list`.
5. Uses `"\n".join()` to convert the updated list back into text.
6. Writes the updated list back to `allow_list.txt`.

## Before and After

| Before | Removed | After |
| --- | --- | --- |
| 192.168.97.225 | Yes | Removed |
| 192.168.158.170 | Yes | Removed |
| 192.168.201.40 | Yes | Removed |
| 192.168.58.57 | No | Kept |
| 192.168.213.128 | No | Kept |

## Files

| File | Purpose |
| --- | --- |
| `update_allow_list.py` | Python script that removes revoked IP addresses |
| `allow_list.txt` | Allow list of IP addresses with access to the restricted subnetwork |

## How to Run

```bash
python update_allow_list.py
Expected output:
Allow list updated. Remaining IP addresses:
192.168.58.57
192.168.213.128
```

## Security Relevance

- Supports least-privilege access by promptly revoking access for former employees.
- Reduces human error compared with manually editing access lists.
- Demonstrates how Python automation supports routine security operations tasks.

## Lessons Learned

- Reading, modifying, and writing files is a core automation pattern in security operations.
- Iterating over a copy of a list, `ip_addresses[:]`, avoids errors when removing items during a loop.
- Small scripts can enforce access control policies consistently.

## Limitations

This is a lab exercise using sample private IP addresses. In production, allow list changes would require approval, logging, backups, and validation before deployment.

Send me a screenshot of the rendered README. Then we will run the script on your phone to get one clean output screenshot as evidence, and this repo will be done.
