This Lab assumes a functional state for both AD (Windows AD Server) and Web (Rocky Linux)

On the Web Server, run the following:

Sudo Dnf Install realmd samba samba-common oddjob oddjob-mkhomedir sssd
sudo realm join --user=first.last-adm@FIRST.LOCAL first.local

Capitalization is important.

You should then be prompted for your password, enter it.

If this is successful, then realm list should show you newly joined to your domain.