# Incident Response Checklist (Abbreviated)

**Trigger:** suspected ransomware.

1. **Isolate**
   - Quarantine affected hosts; disable lateral movement (block SMB/WinRM where possible).
   - Pull network cable or isolate VLANs; snapshot volatile data if safe.

2. **Contain**
   - Disable compromised accounts; rotate credentials/secrets.
   - Block known C2 and exfil endpoints.

3. **Eradicate**
   - Remove persistence (scheduled tasks, services, run keys).
   - Reimage or restore from known-good backups.

4. **Recover**
   - Validate integrity; bring back priority services first (RTO/RPO).
   - Monitor closely for reinfection.

5. **Learn**
   - Root cause analysis; update detections; policy/process improvements.
