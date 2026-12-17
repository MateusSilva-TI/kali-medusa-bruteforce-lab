# Etapa 0 — Configuração do Ambiente e Reconhecimento Inicial

> [← Voltar ao README principal](../README.md) | [Próxima etapa: Ataque FTP →](ataque-ftp.md)

## 1. Objetivo

Documentar a preparação do laboratório controlado no VirtualBox utilizando rede interna (*Host-Only*), a verificação de conectividade entre as máquinas virtuais e o reconhecimento inicial dos serviços expostos no alvo.

## 2. Topologia e Especificações do Ambiente

| Componente | Papel no Laboratório | Usuário | Interface / IP | Observações |
|---|---|---|---|---|
| **Kali Linux** | Máquina atacante / auditoria | `mateus@kali` | `eth0` — `192.168.56.102/24` | VirtualBox Host-Only |
| **Metasploitable 2** | Máquina alvo intencionalmente vulnerável | `msfadmin@metasploitable` | `eth0` — `192.168.56.101/24` | VirtualBox Host-Only |

### Ferramentas validadas

- **Nmap:** `7.99` (`nmap --version`)
- **Medusa:** `v2.3` (`medusa --version` — exibe a versão no cabeçalho antes da validação de flags)
- **enum4linux:** `v0.9.1`
- **Clientes de validação:** `ftp`, `smbclient` e navegador Firefox (com DevTools)

## 3. Verificação de Rede e Ferramentas

### 3.1. Endereçamento IP das máquinas

No **Kali Linux**:

```bash
ip a
```

![Endereço IP do Kali Linux](../images/ambiente/kali-ip.png)

No **Metasploitable 2**:

```bash
ip a
```

![Endereço IP do Metasploitable 2](../images/ambiente/metasploitable-ip.png)

### 3.2. Teste de conectividade

Foi enviado um teste ICMP com 3 pacotes para confirmar a comunicação na rede *Host-Only*:

```bash
ping -c 3 192.168.56.101
```

Resultado: `3 packets transmitted, 3 received, 0% packet loss`.

![Teste de conectividade com ping](../images/ambiente/teste-ping.png)

### 3.3. Versões das ferramentas principais

```bash
nmap --version
```

![Versão do Nmap](../images/ambiente/nmap-versao.png)

```bash
medusa --version
```

![Versão do Medusa](../images/ambiente/medusa-versao.png)

## 4. Reconhecimento Geral de Serviços (Nmap)

Para mapear a superfície de ataque do alvo, foi executado um escaneamento com detecção de versões de serviço (`-sV`):

```bash
nmap -sV 192.168.56.101
```

![Identificação de serviços no Metasploitable 2](../images/ambiente/nmap-servicos-metasploitable.png)

### Principais serviços identificados relevantes para o desafio

| Porta | Serviço | Versão / Banner detectado | Etapa relacionada |
|---|---|---|---|
| `21/tcp` | `ftp` | `vsftpd 2.3.4` | [Etapa 1 — FTP](ataque-ftp.md) |
| `80/tcp` | `http` | `Apache httpd 2.2.8 ((Ubuntu) DAV/2)` | [Etapa 2 — Web (DVWA)](ataque-web.md) |
| `139/tcp` | `netbios-ssn` | `Samba smbd 3.X - 4.X (workgroup: WORKGROUP)` | [Etapa 3 — SMB](ataque-smb.md) |
| `445/tcp` | `netbios-ssn` | `Samba smbd 3.X - 4.X (workgroup: WORKGROUP)` | [Etapa 3 — SMB](ataque-smb.md) |
| `2121/tcp` | `ftp` | `ProFTPD 1.3.1` | Serviço FTP secundário identificado |

Além dessas portas, o escaneamento revelou diversos outros serviços legados abertos (`22/tcp` SSH, `23/tcp` Telnet, `25/tcp` SMTP, `3306/tcp` MySQL, `5432/tcp` PostgreSQL, `8180/tcp` Tomcat, entre outros), característicos da imagem de treinamento Metasploitable 2.

---

**Status da etapa:** Concluída.
