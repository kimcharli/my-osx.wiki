
# vSRX console on VMware

- VMware fuston 8.5.10
- vSRX 18.2 -  junos-vsrx-x86-64-18.2R1.9.ide.ova

edit vmx file
```
serial0.present = "TRUE"
serial0.fileType = "network"
serial0.fileName = "telnet://127.0.0.1:9001"
serial0.startConnected = "TRUE"
serial0.yieldOnMsrRead = "TRUE"
```

