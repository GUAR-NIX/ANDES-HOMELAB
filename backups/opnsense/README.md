🇺🇸 **English** · 🇪🇸 [Español](README.es.md)

# OPNsense configuration backup

In the real environment, `scripts/fase9/opnsense-backup.sh` exports the firewall's `config.xml` every day at 03:15,
encrypts it with Ansible Vault and stores it here as `config.xml.vault` (one commit per change). See
[ADR-0008](../../docs/adr/ADR-0008-opnsense-xml-cifrado.md) and [RB-DR-04](../../docs/dr/RB-DR-04-firewall.md) (Spanish).

**This is the public version of the repository:** the encrypted file is not included, because it contains the complete
firewall configuration and the internal CA key. Even encrypted, publishing it would allow unlimited attempts to
decrypt it.
