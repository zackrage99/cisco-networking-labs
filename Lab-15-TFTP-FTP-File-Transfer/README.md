# TFTP and FTP File Transfer – Cisco Packet Tracer

## Lab Overview

This lab demonstrates two methods of transferring files from a server to Cisco routers using **TFTP (Trivial File Transfer Protocol)** and **FTP (File Transfer Protocol)**.

The objective is to transfer the IOS image file `asa842-k8.bin` from the server to the flash memory of two routers:

- **Router1 (R1):** Uses TFTP to retrieve the file.
- **Router0 (R0):** Uses FTP to retrieve the file.

## Network Topology

![Network Topology](Topology.png)

- **Router0 (R0):** Receives the file from the server using FTP.
- **Router1 (R1):** Receives the file from the server using TFTP.
- **Server0:** Provides both TFTP and FTP services.
- Both routers are configured with OSPF.

---

## 1. TFTP File Transfer – Router1 (R1)

TFTP is enabled by default on the Packet Tracer server.

On Router1, I executed:

```cisco
copy tftp: flash:
```

The router prompts for the following information:

1. **Remote host:** `192.168.3.1` (Server IP address).
2. **Source filename:** `asa842-k8.bin`.
3. **Destination filename:** Press Enter to use the same filename.

The router returns `OK`, indicating that the file was successfully transferred from the TFTP server to Router1's flash memory.

### TFTP Commands

![R1 TFTP Commands](R1-TFTP-Commands.png)

### Flash Verification

I used the following command to verify that the file exists in Router1's flash memory:

```cisco
show flash
```

![R1 TFTP Flash Verification](R1-TFTP-Flash-Verification.png)

---

## 2. FTP File Transfer – Router0 (R0)

FTP is enabled by default on the Packet Tracer server.

First, I opened the server's FTP configuration, deleted the default FTP user, and created a new user:

- **Username:** `zack`
- **Password:** `ccna`

### Configuring FTP Credentials

On Router0, I configured the FTP credentials:

```cisco
ip ftp username zack
ip ftp password ccna
```

These commands preconfigure the username and password that Router0 uses to authenticate with the FTP server.

![R0 FTP Credentials Configuration](R0-FTP-Credentials.png)

### FTP File Transfer

On Router0, I executed:

```cisco
copy ftp: flash:
```

The router prompts for the following information:

1. **Remote host:** `192.168.3.1` (Server IP address).
2. **Source filename:** `asa842-k8.bin`.
3. **Destination filename:** Press Enter to use the same filename.

The router returns `OK`, indicating that the file was successfully transferred from the FTP server to Router0's flash memory.

### FTP Commands

![R0 FTP Commands](R0-FTP-Commands.png)

### Flash Verification

I used the following command to verify that the file exists in Router0's flash memory:

```cisco
show flash
```

![R0 FTP Flash Verification](R0-FTP-Flash-Verification.png)

---

## 3. TFTP vs FTP

| Feature | TFTP | FTP |
|---|---|---|
| Authentication | No authentication | Username and password |
| Transport protocol | UDP | TCP |
| Default port | 69 | 21 (control connection) |
| Complexity | Simple | More features |
| File management | Basic file transfer | Supports directory and file management |

---

## 4. Important Notes

- Router1 uses **TFTP**, while Router0 uses **FTP**.
- Both routers are configured with OSPF.
- The server IP address used for file transfers is `192.168.3.1`.
- The transferred file is `asa842-k8.bin`.
- Both protocols successfully transferred the file to the routers' flash memory.
- In real-world environments, TFTP and FTP services can be hosted on Windows Server or Linux servers.
- Packet Tracer has limitations when simulating FTP. Although FTP supports directory browsing and file management, including adding and deleting files, these capabilities cannot be fully demonstrated in this lab.

---

## 5. Key Commands Summary

### Router1 – TFTP

```cisco
copy tftp: flash:
show flash
```

### Router0 – FTP

```cisco
ip ftp username zack
ip ftp password ccna
copy ftp: flash:
show flash
```

---

## Conclusion

This lab demonstrates two different methods of transferring files from a centralized server to Cisco router flash memory.

Router1 retrieves the file using TFTP, while Router0 retrieves the same file using FTP with username and password authentication.

Finally, `show flash` is used on both routers to verify successful file transfers.
