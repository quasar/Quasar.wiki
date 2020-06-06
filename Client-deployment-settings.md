## Basic settings

### Client identification

The client identification acts as a way to associate a tag with the client. It should help you to recognize the client once it has been deployed, since it can be difficult to keep an overview with many different client settings per deployment.

### Process mutex

The process mutex ensures that only one instance of the client is running on the same system. It should be unique and not re-used for new client deployments. One of the first checks a client performs after startup is to check if the mutex has been used. If it is already in use on the system, the client process is terminated.

### Unattended mode

The unattended mode allows remote control of the client without user interaction. When the unattended mode is not activated a small icon will be shown in the taskbar. Additionally notifications will be shown for non-visible actions such as starting a remote desktop session or a file transfer.

## Connection settings

### Connection hosts

The hosts list is used to store all available hosts which the client can connect to. A new host can be added by entering an IP (v4 or v6) address or hostname in combination with a port number. The DNS resolution for hostnames will prefer resolved IPv4 addresses and only use the resolved IPv6 address if no IPv4 address is available.

### Reconnect delay

The reconnect delay defines the time to wait between subsequent connection attempts. The default number is usually sufficient.

## Installation settings

## Assembly settings

## Monitoring settings