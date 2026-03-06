[← Voltar ao Relatório Principal](../README.md)

---

# 07 — Recomendações e Remediação

> *"Do caos à ordem — plano de ação priorizado para proteger o sistema."*

---

## Plano de Remediação Priorizado

### Prioridade 1 — IMEDIATA (Backdoors e Shells)

> **Eliminar todos os vetores de root shell sem autenticação.**

| Ação | Serviços Afetados | Referência |
|:-----|:-------------------|:-----------|
| Remover vsftpd 2.3.4 ou atualizar para versão sem backdoor | FTP `:21` → bindshell `:6200` | [02-backdoors.md](02-backdoors.md) |
| Desabilitar porta 1524 (ingreslock) | Bindshell `:1524` | [02-backdoors.md](02-backdoors.md) |
| Atualizar Samba para ≥3.0.25 | SMB `:139/445` | [02-backdoors.md](02-backdoors.md) |
| Remover UnrealIRCd ou instalar build oficial | IRC `:6667` | [02-backdoors.md](02-backdoors.md) |
| Desabilitar distccd ou aplicar ACLs | distccd `:3632` | [02-backdoors.md](02-backdoors.md) |
| Desabilitar R-services (rshd/rlogind/rexecd) | `:512-514` | [02-backdoors.md](02-backdoors.md) |
| Remover Telnet e substituir por SSH seguro | Telnet `:23` | [03-credenciais.md](03-credenciais.md) |

---

### Prioridade 2 — URGENTE (Credenciais e Autenticação)

> **Rotacionar credenciais e eliminar acesso padrão.**

| Ação | Detalhe |
|:-----|:--------|
| **Rotacionar todas as senhas** | `msfadmin`, `postgres`, `service`, `sys`, `klog`, `tomcat`, `admin` |
| **Implementar autenticação por chave SSH** | Desabilitar password auth em `/etc/ssh/sshd_config` |
| **Reforçar senhas** | Mínimo 12 caracteres, complexidade obrigatória |
| **Definir senha para MySQL root** | Atualmente aceita acesso sem senha via rede |
| **Alterar credenciais PostgreSQL** | Não usar `postgres:postgres` |
| **Alterar credenciais Tomcat** | Não usar `tomcat:tomcat` |
| **Remover ou proteger DVWA/Mutillidae** | Apps intencionalmente vulneráveis expostas |

---

### Prioridade 3 — ALTA (Exposição de Dados)

> **Fechar vazamentos de dados e restringir compartilhamentos.**

| Ação | Detalhe |
|:-----|:--------|
| **Restringir NFS exports** | Aplicar `root_squash`, limitar a IPs específicos, remover `/` do export |
| **Aplicar ACLs em SMB** | Desabilitar acesso anônimo, proteger shares `tmp` e `opt` |
| **Firewall em MySQL/PostgreSQL** | Restringir acesso a localhost ou IPs autorizados |
| **Desabilitar VNC/X11** | Se não necessários; caso contrário, usar VPN + autenticação forte |
| **Corrigir rpcbind** | Filtrar ou desabilitar serviços RPC desnecessários |

---

### Prioridade 4 — MÉDIO (Hardening Geral)

> **Fortalecer a postura de segurança do sistema.**

| Ação | Detalhe |
|:-----|:--------|
| **Atualizar kernel** | `2.6.24` está EOL desde 2008 — múltiplos kernel exploits disponíveis |
| **Atualizar Apache** | `2.2.8` para versão atual com patches |
| **Desabilitar SSLv2** | SMTP Postfix aceita SSLv2 com cifras fracas |
| **Desabilitar VRFY no SMTP** | Permite enumeração de usuários locais |
| **Atualizar BIND** | `9.4.2` com versão divulgada — CVE-2009-0696 |
| **Implementar firewall** | `iptables` com política deny-by-default |
| **Instalar fail2ban** | Proteção contra brute force |
| **Implementar logging** | Centralizar logs com syslog remoto |

---

## Superfícies Testadas — Resultado Contido

> Nem todas as tentativas de exploração tiveram sucesso. As seguintes superfícies foram testadas mas **não foram exploráveis**:

| Superfície | Teste | Resultado | Evidência |
|:-----------|:------|:----------|:----------|
| ProFTPD mod_copy | SITE CPFR/CPTO | ❌ mod_copy não carregado | [`logs/proftpd_modcopy_msf.txt`](../logs/proftpd_modcopy_msf.txt) |
| ProFTPD mod_copy | Teste manual | ❌ `500 not understood` | [`logs/proftpd_site_cpfr.txt`](../logs/proftpd_site_cpfr.txt) |
| DNS Zone Transfer | AXFR | ❌ Transferência negada | [`logs/dns_zone_transfer.txt`](../logs/dns_zone_transfer.txt) |
| MySQL Webshell | INTO OUTFILE | ❌ Permissão negada (Errcode 13) | [`logs/mysql_webshell.txt`](../logs/mysql_webshell.txt) |
| rpc.statd | Exploração | ❌ Módulo MSF ausente | [`logs/rpc_statd_probe.txt`](../logs/rpc_statd_probe.txt) |
| SMTP Relay | Relay test | ❌ `554 Relay access denied` | [`logs/smtp_openrelay.txt`](../logs/smtp_openrelay.txt) |

---

## Timeline do Engagement

![Timeline do Pentest](../assets/diagrams/07-timeline.png)



## Scorecard Final

| Métrica | Valor |
|:--------|:------|
| **Portas abertas** | 23 |
| **Shells root obtidos** | 8 (6 backdoors + rsh + Java RMI) |
| **Credenciais descobertas** | 7 contas |
| **Databases acessíveis** | 5 (MySQL) + 3 (PostgreSQL) |
| **Sessões meterpreter** | 3 (Tomcat, PostgreSQL, Java RMI) |
| **Arquivos exfiltrados** | 4 (passwd, shadow, unshadowed, tomcat-users.xml) |
| **Hashes cracked** | 3 de 7 |
| **Capturas de tela** | 2 (VNC + X11) |
| **Superfícies contidas** | 6 tentativas sem sucesso |

---

## Conclusão

> **O sistema Metasploitable 2 está completamente comprometido em múltiplas camadas independentes.** A combinação de backdoors pré-instalados, credenciais padrão, serviços legados sem autenticação e compartilhamentos irresponsáveis torna a máquina indefensável em seu estado atual.

> **Recomendação final:** Tratar o host como totalmente comprometido, coletar imagens forenses, reconstruir a partir de mídia confiável e instrumentar com logging/EDR antes de retornar à produção.

---

<p align="center">
  <sub>Relatório finalizado em Março 2026 · Ambiente de laboratório isolado</sub>
</p>

[⬅️ Anterior: Desktop Remoto](06-desktop-remoto.md) · [🏠 Voltar ao Início](../README.md)
