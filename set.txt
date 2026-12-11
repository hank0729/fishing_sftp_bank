Port 22
PubkeyAuthentication yes
PasswordAuthentication no
AuthenticationMethods publickey
PermitEmptyPasswords no
StrictModes yes

AllowUsers sftpuser
AllowTcpForwarding no
AllowAgentForwarding no
PermitTTY no
X11Forwarding no
PermitTunnel no

AuthorizedKeysFile C:/ProgramData/ssh/%u_authorized_keys

Subsystem sftp internal-sftp

Match User sftpuser
    ChrootDirectory D:/upload
    ForceCommand internal-sftp -d /incoming
