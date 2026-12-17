# Auditoria de Credenciais e Ataques de Força Bruta com Kali Linux e Medusa

> **Aviso Ético e Educacional:** Todas as atividades documentadas neste repositório foram executadas exclusivamente em um **ambiente de laboratório isolado** (rede *Host-Only* no VirtualBox), utilizando máquinas virtuais voltadas ao ensino de segurança ofensiva (**Kali Linux** e **Metasploitable 2 / DVWA**). As técnicas descritas têm finalidade estritamente educacional e de fortalecimento defensivo.

## Sobre o Projeto

Este repositório reúne a implementação, as evidências, as wordlists e a documentação técnica do desafio prático da **DIO** focado em **testes de força bruta, password spraying, enumeração de serviços e análise de mitigação** utilizando **Kali Linux** e **Medusa**.

### Objetivos Alcançados

- Configurar um laboratório virtual isolado entre **Kali Linux** (auditoria) e **Metasploitable 2** (alvo vulnerável).
- Executar reconhecimento de rede e serviços expostos com **Nmap**.
- Simular ataques de força bruta em **FTP** e *password spraying* em **SMB** (após enumeração com **enum4linux**).
- Analisar a superfície de autenticação web do **DVWA** e investigar o comportamento dos módulos `http` e `web-form` no **Medusa v2.3**, identificando falsos positivos.
- Validar manualmente as credenciais obtidas (`ftp` e `smbclient`) e propor medidas concretas de mitigação para cada serviço.

---

## Arquitetura do Laboratório

```mermaid
flowchart LR
    K["Kali Linux (mateus@kali)<br/>eth0: 192.168.56.102/24<br/>Nmap 7.99 | Medusa v2.3 | enum4linux"]
    N(("VirtualBox<br/>Rede Host-Only<br/>192.168.56.0/24"))
    M["Metasploitable 2 (msfadmin@metasploitable)<br/>eth0: 192.168.56.101/24<br/>FTP :21 | HTTP/DVWA :80 | SMB :139,:445"]

    K <--> N <--> M
```

| Componente | Sistema / Versão | Endereço IP | Função |
|---|---|---|---|
| **Atacante / Auditor** | Kali Linux (`mateus@kali`) | `192.168.56.102/24` | Execução de varreduras, enumeração e testes com Medusa |
| **Alvo Vulnerável** | Metasploitable 2 (`msfadmin@metasploitable`) | `192.168.56.101/24` | Hospedagem de serviços FTP, HTTP (DVWA) e SMB/Samba |
| **Rede** | VirtualBox Host-Only | `192.168.56.0/24` | Isolamento completo do laboratório sem exposição externa |

---

## Estrutura do Repositório

```text
desafio-medusa/
├── README.md                        # Visão geral do projeto e guia de navegação
├── .gitignore                       # Exclusões padrão de arquivos temporários do sistema
├── docs/
│   ├── ambiente.md                  # Etapa 0: rede, versões das ferramentas e Nmap geral
│   ├── ataque-ftp.md                # Etapa 1: força bruta em FTP e validação manual
│   ├── ataque-web.md                # Etapa 2: análise DVWA e estudo dos módulos do Medusa
│   └── ataque-smb.md                # Etapa 3: enumeração SMB, password spraying e smbclient
├── images/
│   ├── ambiente/                    # Capturas de IP, ping, versões e Nmap inicial
│   ├── ftp/                         # Capturas da etapa FTP
│   ├── web-dvwa/                    # Capturas da análise web no DVWA
│   └── smb/                         # Capturas da enumeração e ataque SMB
├── logs/
│   └── enum4_output.txt             # Saída completa da enumeração via enum4linux
└── wordlists/
    ├── usuarios.txt                 # Usuários gerais para testes FTP/Web
    ├── senhas.txt                   # Senhas comuns para testes FTP/Web
    ├── smb_users.txt                # Usuários selecionados após enumeração SMB
    └── senhas_spray.txt             # Lista enxuta para password spraying em SMB
```

---

## Resumo dos Cenários Executados

| Etapa | Serviço / Porta | Ferramentas | Resultado | Documentação Completa |
|---|---|---|---|---|
| **0. Ambiente e Reconhecimento** | Geral (`nmap -sV`) | `ip`, `ping`, `nmap` | Conectividade confirmada; 23+ serviços mapeados no alvo | [docs/ambiente.md](docs/ambiente.md) |
| **1. Força Bruta em FTP** | FTP (`21/tcp` — `vsftpd 2.3.4`) | `nmap`, `medusa`, `ftp` | Credencial padrão `msfadmin:msfadmin` descoberta e validada (`230 Login successful`) | [docs/ataque-ftp.md](docs/ataque-ftp.md) |
| **2. Análise Web (DVWA)** | HTTP (`80/tcp` — `Apache 2.2.8`) | `nmap`, Firefox DevTools, `medusa` | Fluxo `POST` inspecionado; falsos positivos no módulo `http` diagnosticados e descartados | [docs/ataque-web.md](docs/ataque-web.md) |
| **3. Password Spraying em SMB** | SMB (`139/445/tcp` — `Samba 3.0.20`) | `nmap`, `enum4linux`, `medusa`, `smbclient` | *Null session* identificada; acesso `msfadmin` validado no `ADMIN$` e compartilhamentos listados | [docs/ataque-smb.md](docs/ataque-smb.md) |

---

### Etapa 1 — Força Bruta em FTP (`vsftpd 2.3.4`)

Verificação da porta `21/tcp`, execução do Medusa com 6 tarefas paralelas e confirmação manual via cliente `ftp`:

```bash
nmap -sV -p 21 192.168.56.101
medusa -h 192.168.56.101 -U usuarios.txt -P senhas.txt -M ftp -t 6
ftp 192.168.56.101
```

**Evidência principal:** descoberta da conta `msfadmin` (`[SUCCESS]`) e confirmação com resposta `230 Login successful.`

![Simulação FTP com Medusa e validação manual](images/ftp/medusa-ftp-e-validacao.png)

> Veja todos os detalhes e capturas em [docs/ataque-ftp.md](docs/ataque-ftp.md).

---

### Etapa 2 — Análise de Formulário Web no DVWA

Mapeamento das portas HTTP (`80/tcp` aberta, `8080/tcp` fechada), inspeção da requisição `POST` em `http://192.168.56.101/dvwa/login.php` pelo DevTools (`username`, `password`, `Login=Login`, mensagem `"Login failed"`) e análise do comportamento do Medusa v2.3:

```bash
medusa -h 192.168.56.101 -U usuarios.txt -P senhas.txt -M http \
  -m PAGE:'/dvwa/login.php' \
  -m FORM:'username=^USER^&password=^PASS^&Login=Login' \
  -m 'FAIL=Login failed' -t 6
```

**Diagnóstico técnico:** na versão instalada (**Medusa v2.3**), os parâmetros `PAGE`, `FORM` e `FAIL` não são suportados pelo módulo `-M http` (voltado a autenticação HTTP *Basic/Digest/NTLM*), gerando avisos `WARNING: Invalid method` e retornando falsos positivos (`ACCOUNT FOUND`) para entradas inválidas. A manipulação de formulários HTML pertence ao módulo `-M web-form` (`FORM`, `DENY-SIGNAL`, `FORM-DATA`). Por rigor técnico, o resultado automatizado foi classificado como **inconclusivo**.

![Diagnóstico do módulo http no Medusa v2.3](images/web-dvwa/medusa-http-resultados.png)

> Veja a análise completa em [docs/ataque-web.md](docs/ataque-web.md).

---

### Etapa 3 — Enumeração e Password Spraying em SMB

Reconhecimento das portas `139` e `445`, enumeração anônima com `enum4linux`, criação de wordlists direcionadas (`smb_users.txt` e `senhas_spray.txt`), ataque com módulo `smbnt` e validação dos compartilhamentos com `smbclient`:

```bash
nmap -p 139,445 192.168.56.101
enum4linux -a 192.168.56.101 | tee enum4_output.txt
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t2 -T 50
smbclient -L //192.168.56.101 -U msfadmin
```

**Evidências principais:** sessão nula permitida no Samba (`Samba 3.0.20-Debian`), compartilhamento `tmp` listável anonimamente, credencial `msfadmin` confirmada com `SUCCESS (ADMIN$ - Access Allowed)` e listagem dos compartilhamentos (`print$`, `tmp`, `opt`, `IPC$`, `ADMIN$`, `msfadmin`).

![Password spraying em SMB bem-sucedido](images/smb/medusa-smb-sucesso.png)

> Veja a análise completa e a tabela de compartilhamentos em [docs/ataque-smb.md](docs/ataque-smb.md) e o log bruto em [logs/enum4_output.txt](logs/enum4_output.txt).

---

## Wordlists Utilizadas

| Arquivo | Aplicação | Conteúdo resumido |
|---|---|---|
| [`wordlists/usuarios.txt`](wordlists/usuarios.txt) | FTP e Web | `msfadmin`, `admin`, `user`, `guest` |
| [`wordlists/senhas.txt`](wordlists/senhas.txt) | FTP e Web | 7 senhas fracas comuns (`123456`, `admin123`, `msfadmin`, etc.) |
| [`wordlists/smb_users.txt`](wordlists/smb_users.txt) | SMB (pós-enumeração) | `user`, `msfadmin`, `service` |
| [`wordlists/senhas_spray.txt`](wordlists/senhas_spray.txt) | SMB (*password spraying*) | `password`, `123456\Welcome123`, `msfadmin` |

---

## Medidas de Mitigação Recomendadas

- **Política de senhas e gestão de credenciais:** remover imediatamente contas e senhas padrão, exigir senhas longas/complexas e aplicar bloqueio temporário de contas (*Account Lockout*).
- **Proteção contra força bruta e automação:** implementar *rate limiting*, atraso exponencial e ferramentas como **Fail2ban** para bloquear IPs após falhas repetidas em FTP, HTTP e SMB.
- **Criptografia em trânsito:** substituir **FTP** por **SFTP/FTPS** e servir aplicações web exclusivamente sobre **HTTPS/TLS**.
- **Hardening de SMB/Samba:** desabilitar sessões nulas (*Null Sessions*), desativar **SMBv1**, atualizar o Samba para versões suportadas e aplicar o princípio do menor privilégio em compartilhamentos.
- **Segmentação e monitoramento:** restringir portas administrativas (`21`, `139`, `445`) via firewall/rede interna e centralizar logs de autenticação para detecção precoce de *brute force* e *password spraying*.

---

## Principais Aprendizados

1. **Enumeração direciona o ataque:** no cenário SMB, o uso do `enum4linux` permitiu identificar contas reais e montar uma wordlist enxuta (`smb_users.txt`), reduzindo drasticamente o volume de tentativas.
2. **Validação manual é indispensável:** a etapa do DVWA mostrou na prática como incompatibilidades de parâmetros entre versões/módulos de ferramentas (`http` vs. `web-form` no Medusa v2.3) podem gerar falsos positivos se o analista confiar cegamente no status `ACCOUNT FOUND`.
3. **Defesa em profundidade:** credenciais fracas somadas à ausência de bloqueio de tentativas e à exposição anônima de informações amplificam o risco de comprometimento lateral.

---

## Referências

- [Kali Linux — Site Oficial](https://www.kali.org/)
- [Medusa — Documentação Oficial (Foofus Networks)](http://www.foofus.net/jmk/medusa/medusa.html)
- [Nmap — Manual Oficial](https://nmap.org/book/)
- [DVWA — Damn Vulnerable Web Application](http://www.dvwa.co.uk/)
- [Documentação do GitHub — Sintaxe Markdown](https://docs.github.com/pt/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
