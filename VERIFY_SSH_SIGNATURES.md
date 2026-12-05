# Verifying SSH signatures

CapSync release downloads are signed with SSH signatures. Other projects ship SHA-256 checksums or Sigstore signatures.

To verify the signature of a file, run the two commands listed below. This will first save the trusted key to a file named `pixincreate_trusted_keys` and then use it to verify the signature. Make sure to replace `<filename>` with the actual filename.

For Unix-like systems and Windows (Command Prompt):

```bash
echo pixincreate ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIMleFrzHwueDb1uGCvLOmZi4YLBGdrlDPwae0Vq3zpjY > pixincreate_trusted_keys

ssh-keygen -Y verify -f pixincreate_trusted_keys -I pixincreate -n file -s <filename>.sig < <filename>
```

For Windows (PowerShell):

```powershell
echo 'pixincreate ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIMleFrzHwueDb1uGCvLOmZi4YLBGdrlDPwae0Vq3zpjY' | Out-File -Encoding ascii pixincreate_trusted_keys

Start-Process -Wait -NoNewWindow -RedirectStandardInput <filename> ssh-keygen -ArgumentList "-Y verify -f pixincreate_trusted_keys -I pixincreate -n file -s <filename>.sig"
```

If the file is successfully verified, the output will be:

```
Good "file" signature for pixincreate with ED25519 key SHA256:fGyt2kVbODHwQ4YgP8cBFUVW+l3/Yt7i5VKzRC9mne8
```
