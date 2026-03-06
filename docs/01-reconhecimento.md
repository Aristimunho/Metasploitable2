[← Voltar ao Relatório Principal](../README.md)

---

#  01 — Reconhecimento e Enumeração

> *"A primeira fase de qualquer operação: entender o campo de batalha."*

---

## Mapa de Serviços

<img src="../assets/ports.png" alt="portas" width="600">

---

## Varredura Inicial — Nmap Script Scan

**Comando executado:**
```bash
sudo nmap -sS -sC -sV -O -oA scans/nmap_common 192.168.100.227
```

### Portas Abertas Identificadas

| Porta | Serviço | Versão | Risco |
|:-----:|:--------|:-------|:-----:|
| `21` | FTP | vsftpd **2.3.4** | 🔴 Backdoor conhecida |
| `22` | SSH | OpenSSH **4.7p1** | 🟡 Versão antiga |
| `23` | Telnet | Linux telnetd | 🟠 Cleartext |
| `25` | SMTP | Postfix (SSLv2) | 🟡 VRFY habilitado |
| `53` | DNS | BIND **9.4.2** | 🟡 Versão exposta |
| `80` | HTTP | Apache **2.2.8** | 🟠 Apps vulneráveis |
| `111` | RPC | rpcbind v2 | 🟡 Info leak |
| `139` | NetBIOS | Samba **3.0.20** | 🔴 usermap_script |
| `445` | SMB | Samba **3.0.20** | 🔴 usermap_script |
| `512` | R-exec | netkit-rsh | 🔴 Sem autenticação |
| `513` | R-login | rlogind | 🔴 Sem autenticação |
| `514` | R-shell | rshd | 🔴 Sem autenticação |
| `1099` | Java RMI | GNU Classpath | 🔴 Desserialização |
| `1524` | Bindshell | ingreslock | 🔴 Root shell direta |
| `2049` | NFS | nfs v2-4 | 🔴 `/` exportado p/ todos |
| `2121` | FTP | ProFTPD **1.3.1** | 🟡 Versão antiga |
| `3306` | MySQL | **5.0.51a** | 🔴 Root sem senha |
| `3632` | distccd | distcc v1 | 🔴 CVE-2004-2687 |
| `5432` | PostgreSQL | **8.3.0-8.3.7** | 🟠 Creds padrão |
| `5900` | VNC | protocol 3.3 | 🟠 Senha fraca |
| `6000` | X11 | open display | 🔴 Cookie replay |
| `6667` | IRC | UnrealIRCd | 🔴 Backdoor |
| `8009` | AJP13 | Apache Jserv | 🔴 Ghostcat |
| `8180` | HTTP | Tomcat **5.5** | 🔴 Creds padrão |




## Varredura Completa (65.535 portas)

**Comando:**
```bash
sudo nmap -sS -T4 --min-rate 2000 -p- -oA scans/nmap_tcp 192.168.100.227
```

**Resultado:** Mesmo conjunto de portas abertas — nenhum listener adicional além dos já identificados no script scan. Os 65k+ ports restantes estão em estado `closed/reset`.

---

## Enumeração de Serviços Específicos

### SMB — Shares Anônimos

```bash
smbclient -L //192.168.100.227 -N
```

| Share | Tipo | Acesso |
|:------|:-----|:-------|
| `print$` | Disk | ✅ Leitura anônima |
| `tmp` | Disk | ✅ **Leitura + Escrita** |
| `opt` | Disk | ✅ Leitura anônima |

> 📄 Evidência: [`logs/smb_shares.txt`](../logs/smb_shares.txt) · [`logs/smb_tmp_ls.txt`](../logs/smb_tmp_ls.txt)

---

### NFS — Filesystem Root Exportado

```bash
/usr/sbin/showmount -e 192.168.100.227
```

```
Export list for 192.168.100.227:
/ *
```

> **O filesystem inteiro** (`/`) está exportado para todos (`*`) sem restrição.

> Evidência: [`logs/nfs_exports.txt`](../logs/nfs_exports.txt)

---

### RPC — Mapa de Programas

```bash
rpcinfo -p 192.168.100.227
```

Serviços RPC expostos incluem `mountd` (porta 41216), `nlockmgr`, e `status` em portas altas — sustentando o export NFS irrestrito.

> Evidência: [`logs/rpcinfo.txt`](../logs/rpcinfo.txt) · [`logs/rpc_statd_probe.txt`](../logs/rpc_statd_probe.txt)

---

### SMTP — Enumeração de Usuários

```bash
# VRFY habilitado — vazamento de usuários locais
VRFY root     → 252 2.0.0 root
VRFY msfadmin → 252 2.0.0 msfadmin
```

**Relay test:** Postfix **rejeita** relay não-autenticado (`554 5.7.1 Relay access denied`).

> 📄 Evidência: [`logs/smtp_vrfy.txt`](../logs/smtp_vrfy.txt) · [`logs/smtp_openrelay.txt`](../logs/smtp_openrelay.txt)

---

### DNS — BIND 9.4.2

```bash
dig version.bind chaos txt @192.168.100.227
# Retorna: "9.4.2" — versão completa exposta
```

- **Zone transfer:** Tentativas de `AXFR` contra `metasploitable.local` falham — AXFR restrito.
- **Risco residual:** Versão exposta mantém CVE-2009-0696 no radar.

[➡️ Próximo: Backdoors & Shells](02-backdoors.md)

