## What it exactly does

1. Establish a session to the target xen hypervisor
2. If BCK_LOCAL-OR-SMB_HOST set to SMB, establish a smb session to the target samba server and create output directory
3. Create local output directory for backup. Note that this is a temporary directory when BCK_LOCAL-OR-SMB_HOST is set to SMB
4. For each target VM to backup:
	4.1. Check whether target VM exists on hypervisor
	4.2. Create xen snapshot
	4.3. Download xen snapshot
	4.4. If BCK_LOCAL-OR-SMB_HOST set to SMB:
		4.4.1. Upload snapshot to target samba share
		4.4.2. Remove snapshot stored locally
5. Close all connections
6. If MAIL_ENABLE_REPORT set to True: send an email with all the logs

## Configuration

There are 3 levels of configuration : default configuration within the script overloadable by a configuration file itself overloadable by the arguments given as argument of the script.
Default configuration shall not be changed by the user.

The following table give a description for each of them:

Variable Name | Default Value | Config File Section | Config File Variable | CLI option Short | CLI option Long | Description
------------- | ------------- | ------------- | ------------- | ------------- | ------------- | -------------
N/A | N/A | N/A | N/A |  | --help | Display CLI help
version | N/A | N/A | N/A | -V | --version | Display Script Version
CONF_ACTION_MODE | Backup | CONF | ACTION_MODE | -a | --action | Script mode : Backup or Restore (Restore NOT IMPLEMENTED)
CONF_LOG_PATH | : /var/log/xen_backup_VMs.log | CONF | LOG_PATH | N/A | N/A | 
CONF_CFG_PATH | backup-test.cfg | CONF | CFG_PATH | -c | --config | Use specific configuration file
CONF_DRY_RUN | False | CONF | DRY_RUN | -D | --dry-run | Doesn't do anything, just display what it would have done
CONF_DEBUG_RUN | False | CONF | DEBUG_RUN | -d | --debug | Display script debug action
CONF_VERBOSE_RUN | False | CONF | VERBOSE_RUN | -v | --verbose | Increase log verbosity
BCK_TARGET_VMS | [] | BCK | TARGET_VMS | N/A | N/A | List of target VMs's IPs: [(ip1),(ip2),(ipn)]
BCK_LOCAL-OR-SMB_HOST | LOCAL | BCK | LOCAL-OR-SMB_HOST | N/A | N/A | Whether to store the backup locally or to a remote Samba share
BCK_OUTPUT_DIR | /opt/ | BCK | OUTPUT_DIR | N/A | N/A | If BCK_LOCAL-OR-SMB_HOST set to LOCAL, output path to store the backup on the local machine 
BCK_TIMESTAMP_DIR | False | BCK | TIMESTAMP_DIR | N/A | N/A | If set to True, a subdirectory will be created to save the backup(s), each time the script is run
MAIL_ENABLE_REPORT | False | MAIL | ENABLE_REPORT | N/A | N/A | Enable or disable mail report at the end of the script
MAIL_TO_ADDR | me@contoso.com | MAIL | TO_ADDR | N/A | N/A | email address to send the report to
MAIL_FROM_ADDR | postmaster@contoso.com | MAIL | FROM_ADDR | N/A | N/A | email from header
MAIL_FROM_NAME | postmaster | MAIL | FROM_NAME | N/A | N/A | email from header name
MAIL_SMTP_SERVER | smtp.contoso.com | MAIL | SMTP_SERVER | N/A | N/A | outgoing mail server
MAIL_SMTP_PORT | 25 | MAIL | SMTP_PORT | N/A | N/A | outgoing mail server port
MAIL_USE_SSL | False | MAIL | USE_SSL | N/A | N/A | whether outgoing mail server use ssl or not
MAIL_USE_TLS | False | MAIL | USE_TLS | N/A | N/A | whether outgoing mail server use tls or not
MAIL_SSL_LOGIN |  | MAIL | SSL_LOGIN | N/A | N/A | if MAIL_USE_SSL set to True : login
MAIL_SSL_PASSWORD |  | MAIL | SSL_PASSWORD | N/A | N/A | if MAIL_USE_SSL set to True : password
MAIL_SEND_RETRIES | 3 | MAIL | SEND_RETRIES | N/A | N/A | mail send retry
XEN_HOST_URL | localhost | XEN | HOST_URL | N/A | N/A | xen hypervisor ip address
XEN_HOST_PORT | 80 | XEN | HOST_PORT | N/A | N/A | xen hypervisor port to download backups
XEN_HOST_LOGIN | root | XEN | HOST_LOGIN | N/A | N/A | xen hypervisor login
XEN_HOST_PASSWORD | lolillop | XEN | HOST_PASSWORD | N/A | N/A | xen hypervisor password
SMB_SERVER_DOMAIN | WORKGROUP | SMB | SERVER_DOMAIN | N/A | N/A | Samba Server AD Domain
SMB_SERVER_NAME | my-nice-smb | SMB | SERVER_NAME | N/A | N/A | Samba Server Name
SMB_SERVER_IP | 0.0.0.0 | SMB | SERVER_IP | N/A | N/A | Samba Server IP
SMB_SERVER_PORT | 445 | SMB | SERVER_PORT | N/A | N/A | Samba Server Port
SMB_SERVER_SHARE | / | SMB | SERVER_SHARE | N/A | N/A | Samba Server Path to the share
SMB_CLIENT_LOGIN |  | SMB | CLIENT_LOGIN | N/A | N/A | Samba login
SMB_CLIENT_PASSWORD |  | SMB | CLIENT_PASSWORD | N/A | N/A | Samba password
SMB_CLIENT_NAME |  | SMB | CLIENT_NAME | N/A | N/A | Samba client name
SMB_NTLM_V2 | True | SMB | NTLM_V2 | N/A | N/A | Whether to use NTLM v2 authentication or not
SMB_DIRECT_TCP | True | SMB | DIRECT_TCP | N/A | N/A | Whether to use direct TCP or not
SMB_OUTPUT_DIR | /default/share/ | SMB | OUTPUT_DIR | N/A | N/A | If BCK_LOCAL-OR-SMB_HOST set to SMB, output path to store the backup on the remote samba share

## Methods and Objects

![Methods and Objects](https://github.com/JayBeeDe/xen-backup-VMs/blob/master/Documentation-Classes.png)