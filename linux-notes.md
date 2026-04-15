#Linux Notes - Day 1

##Filesystem Structure
- /is the root of everything
- /etc contains system configuration
- /var/log contains system logs
- /usr/bin contains installed programs
- /home is teh user workspace
- /proc exposes live kernel data

## Key Commands
- pwd - prints current location
- ls -la - lists all files including hidden
- chmod 600 - owner read/write only
- chmod 644 - owner read/write, others read
- find ~ -name "*.txt" - search for files
- which ls - find where a command lives

## Permissions
- r=4 w=2 x=1
- 600 = SSH keys
- 644 = standard files
- 755 = scripts and directories