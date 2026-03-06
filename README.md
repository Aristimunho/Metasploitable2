<p align="center">
  <img src="assets/architecture-diagram.png" alt="Arquitetura do Alvo" width="500"/>
</p>

<h1 align="center">
  METASPLOITABLE 2 — Relatório de Pentest
</h1>

<p align="center">
  <img src="https://img.shields.io/badge/STATUS-COMPROMETIDO-black?style=for-the-badge&logo=hackthebox&logoColor=green" alt="Status"/>
  <img src="https://img.shields.io/badge/VULNS-30+-black?style=for-the-badge&logo=bugcrowd&logoColor=green" alt="Vulns"/>
  <img src="https://img.shields.io/badge/SHELLS-8_root-black?style=for-the-badge&logo=gnometerminal&logoColor=green" alt="Shells"/>
  <img src="https://img.shields.io/badge/CREDS-7_contas-black?style=for-the-badge&logo=keycdn&logoColor=green" alt="Creds"/>
</p>

<p align="center">
  <b>Teste de penetração contra Metasploitable 2 — do reconhecimento ao domínio.</b><br/>
  <sub>Março 2026 · Ambiente de laboratório isolado</sub>
</p>

---
<details>
<summary><b>Perfil do Alvo</b></summary>

<br/>

| Campo | Detalhe |
|:------|:--------|
| Host | `192.168.100.227/24` |
| Hostname | `metasploitable` |
| MAC | `52:54:00:2E:F7:45` · QEMU virtual NIC |
| Rede | Lab network · `eth0` · `192.168.100.0/24` |
| Plataforma | Metasploitable 2 VM |
| Sistema | Ubuntu 8.04 (Hardy) · Kernel `2.6.24-16-server` |

</details>

<details>
<summary><b>Resumo de Comprometimento</b></summary>

<br/>

<p align="center">
  <img src="assets/resumo-relatorio.png" alt="relatório de comprometimento" width="800"/>
</p>

</details>

<details>
<summary><b>Relatório</b></summary>

<br/>

> Cada seção é um documento detalhado com evidências, comandos e screenshots.

| # | Seção | Descrição |
|:-:|:------|:----------|
| 1 | [**01 — Reconhecimento**](docs/01-reconhecimento.md) | Varredura de portas, enumeração de serviços, mapeamento da superfície de ataque |
| 2 | [**02 — Backdoors & Shells**](docs/02-backdoors.md) | 6 backdoors explorados com root instantâneo (vsftpd, ingreslock, Samba, UnrealIRCd, distccd, R-services) |
| 3 | [**03 — Credenciais**](docs/03-credenciais.md) | Brute force FTP, credential reuse SSH/Telnet, cracking do `/etc/shadow` |
| 4 | [**04 — Aplicações Web**](docs/04-aplicacoes-web.md) | Tomcat Manager + WAR deploy, DVWA command injection, Mutillidae RCE, Ghostcat |
| 5 | [**05 — Dados Expostos**](docs/05-dados-expostos.md) | NFS root export, MySQL sem senha, PostgreSQL + meterpreter, leak de shadow |
| 6 | [**06 — Desktop Remoto**](docs/06-desktop-remoto.md) | VNC brute force + screenshot, X11 cookie replay + captura de tela |
| 7 | [**07 — Recomendações**](docs/07-recomendacoes.md) | Plano de remediação priorizado + superfícies contidas |

</details>

<details>
<summary><b>Estrutura do Repositório</b></summary>

<br/>

```
evidence/
├── README.md                    # ← Você está aqui
├── docs/                        # Relatório detalhado por categoria
│   ├── 01-reconhecimento.md
│   ├── 02-backdoors.md
│   ├── 03-credenciais.md
│   ├── 04-aplicacoes-web.md
│   ├── 05-dados-expostos.md
│   ├── 06-desktop-remoto.md
│   └── 07-recomendacoes.md
├── assets/                      # Screenshots e payloads
│   ├── architecture-diagram.png
│   ├── vsftpd-root-shell.png
│   ├── samba-root.png
│   ├── tomcat-manager.png
│   ├── tomcat-meterpreter.png
│   └── ...
├── scans/                       # Outputs do Nmap (.nmap/.gnmap/.xml)
├── logs/                        # Transcrições de exploits (txt/html)
├── loot/                        # Dados exfiltrados (passwd, shadow, etc.)
├── scripts/                     # Helpers (expect, python)
└── wordlists/                   # Listas de usuários e senhas
```

</details>

---

## Tools

<table>
<tr>
<td align="center" width="11%">
<img src="assets/icon-nmap.png" width="64"/><br/>
<sub><b>Nmap</b></sub><br/>
<sub>7.95</sub>
</td>
<td align="center" width="11%">
<img src="assets/icon-metasploit.png" width="64"/><br/>
<sub><b>Metasploit</b></sub><br/>
<sub>Framework</sub>
</td>
<td align="center" width="11%">
<img src="assets/icon-hydra.png" width="64"/><br/>
<sub><b>Hydra</b></sub><br/>
<sub>9.x</sub>
</td>
<td align="center" width="11%">
<img src="assets/icon-john.png" width="64"/><br/>
<sub><b>John</b></sub><br/>
<sub>1.9</sub>
</td>
<td align="center" width="11%">
<img src="assets/icon-netcat.png" width="64"/><br/>
<sub><b>Netcat</b></sub><br/>
<sub>GNU</sub>
</td>
<td align="center" width="11%">
<img src="assets/icon-smbclient.png" width="64"/><br/>
<sub><b>smbclient</b></sub><br/>
<sub>Samba</sub>
</td>
<td align="center" width="11%">
<img src="assets/icon-curl.png" width="64"/><br/>
<sub><b>curl</b></sub><br/>
<sub>HTTP</sub>
</td>
<td align="center" width="11%">
<img src="assets/icon-vnc.png" width="64"/><br/>
<sub><b>vncsnapshot</b></sub><br/>
<sub>0.2</sub>
</td>
<td align="center" width="11%">
<img src="assets/icon-kali.png" width="64"/><br/>
<sub><b>Kali Linux</b></sub><br/>
<sub>2025.x</sub>
</td>
</tr>
</table>

---

## Disclaimer

> Este relatório documenta um teste de penetração realizado em **ambiente de laboratório controlado** contra uma máquina virtual **propositalmente vulnerável** (Metasploitable 2). Todas as técnicas foram aplicadas exclusivamente para fins educacionais e de treinamento. **Não replique estas ações em sistemas sem autorização explícita.**

---

<p align="center">
  <sub>Relatório gerado em Março/2026 · Ambiente de laboratório isolado</sub>
</p>
