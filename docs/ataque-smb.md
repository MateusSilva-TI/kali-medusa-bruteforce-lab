# Etapa 3 — Enumeração e Password Spraying em SMB com Medusa

> [← Etapa anterior: Análise Web (DVWA)](ataque-web.md) | [README principal](../README.md)

## 1. Objetivo

Documentar o reconhecimento, a enumeração anônima de usuários/compartilhamentos e o teste de *password spraying* contra o serviço **SMB/Samba** do Metasploitable 2 utilizando **Nmap**, **enum4linux**, **Medusa** (`smbnt`) e **smbclient**.

## 2. Ambiente Utilizado

| Item | Configuração |
|---|---|
| Máquina atacante | Kali Linux (`192.168.56.102`) |
| Máquina alvo | Metasploitable 2 (`192.168.56.101`) |
| Virtualização / Rede | VirtualBox — Host-Only |
| Ferramentas | Nmap 7.99, enum4linux v0.9.1, Medusa v2.3, smbclient |
| Serviço / Portas | SMB/Samba (`Samba 3.0.20-Debian`) — `139/tcp` e `445/tcp` |

## 3. Reconhecimento do Serviço SMB

Inicialmente, as portas padrão do protocolo SMB foram verificadas com o Nmap:

```bash
nmap -p 139,445 192.168.56.101
```

Ambas foram identificadas como abertas:

- `139/tcp` — `netbios-ssn` (NetBIOS Session Service)
- `445/tcp` — `microsoft-ds` (Microsoft-DS / SMB)

![Verificação das portas SMB com Nmap](../images/smb/nmap-portas-smb.png)

Também foi executada a identificação de serviço e versão (`nmap -sV -p 139,445 192.168.56.101`), confirmando o serviço Samba no grupo de trabalho `WORKGROUP`.

## 4. Enumeração Anônima com `enum4linux`

Em seguida, foi realizada a enumeração completa salvando o registro em arquivo (disponível em [`logs/enum4_output.txt`](../logs/enum4_output.txt)):

```bash
enum4linux -a 192.168.56.101 | tee enum4_output.txt
```

### Principais informações obtidas

- **Sessão nula (*Null Session*) permitida:** `Server 192.168.56.101 allows sessions using username '', password ''`.
- **Identificação do servidor:** `METASPLOITABLE` — `Samba 3.0.20-Debian` — grupo `WORKGROUP`.
- **Contas enumeradas (via consulta de usuários e RID cycling):** 35 contas listadas no bloco de usuários, incluindo contas interativas como `msfadmin` (`RID 0xbb8`), `user` (`RID 0xbba`) e `service` (`RID 0xbbc`), além de contas de sistema (`root`, `nobody`, `postgres`, `mysql`, `www-data`, etc.).
- **Política de senhas com dados divergentes:** a consulta retornou `Minimum password length: 5` em `Password Info` e `Minimum Password Length: 0` via `rpcclient` (com `Password Complexity: Disabled` e `Account Lockout Threshold: None`), mostrando ausência de bloqueio de conta por tentativas inválidas.

### Compartilhamentos identificados na enumeração anônima

| Compartilhamento | Tipo | Comentário | Resultado observado (`enum4linux`) |
|---|---|---|---|
| `print$` | Disk | Printer Drivers | Mapping: `DENIED` |
| `tmp` | Disk | `oh noes!` | Mapping: `OK` / Listing: `OK` |
| `opt` | Disk | — | Mapping: `DENIED` |
| `IPC$` | IPC | IPC Service (`Samba 3.0.20-Debian`) | Mapping: `N/A` |
| `ADMIN$` | IPC | IPC Service (`Samba 3.0.20-Debian`) | Mapping: `DENIED` |

> [!NOTE]
> A exposição de nomes de contas via enumeração anônima aumenta significativamente a precisão de ataques de autenticação, embora nem todas as contas enumeradas possuam shell ou login SMB ativo.

## 5. Criação das Wordlists e Password Spraying com Medusa

Com base nos usuários identificados durante a enumeração, foram geradas listas focadas para reduzir ruído e simular um cenário de *password spraying* (poucas senhas testadas contra múltiplas contas):

- [`smb_users.txt`](../wordlists/smb_users.txt): `user`, `msfadmin`, `service`
- [`senhas_spray.txt`](../wordlists/senhas_spray.txt): `password`, `123456\Welcome123`, `msfadmin` *(observação: na geração via `echo -e "password\n123456\Welcome123\nmsfadmin"`, a ausência do `\n` antes de `Welcome123` manteve `123456\Welcome123` como uma única entrada na wordlist)*

![Criação das wordlists para SMB](../images/smb/criacao-wordlists-smb.png)

Comando executado no Medusa utilizando o módulo `smbnt`, com controle de concorrência (`-t2 -T 50`):

```bash
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t2 -T 50
```

### Resultado obtido

O Medusa identificou uma combinação válida e confirmou acesso ao compartilhamento administrativo `ADMIN$`:

```text
ACCOUNT FOUND: [smbnt] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS (ADMIN$ - Access Allowed)]
```

![Ataque de password spraying SMB bem-sucedido com Medusa](../images/smb/medusa-smb-sucesso.png)

## 6. Validação Manual com `smbclient`

Após a descoberta da credencial, o acesso autenticado foi validado com o `smbclient`:

```bash
smbclient -L //192.168.56.101 -U msfadmin
```

Com a conta autenticada (`WORKGROUP\msfadmin`), foi possível listar os compartilhamentos do servidor, incluindo o diretório pessoal `msfadmin` (`Home Directories`):

- `print$` (Disk — Printer Drivers)
- `tmp` (Disk — oh noes!)
- `opt` (Disk)
- `IPC$` (IPC — IPC Service)
- `ADMIN$` (IPC — IPC Service)
- `msfadmin` (Disk — Home Directories)

![Listagem de compartilhamentos SMB após login bem-sucedido](../images/smb/smbclient-listagem.png)

## 7. Recomendações de Mitigação

- **Desabilitar sessões nulas (*Null Sessions* / `restrict anonymous`)** para impedir a enumeração anônima de usuários, grupos e compartilhamentos.
- **Implementar política de senhas fortes e bloqueio de contas (*Account Lockout Policy*)** para conter ataques de *brute force* e *password spraying*.
- **Aplicar o princípio do menor privilégio** nos compartilhamentos SMB, restringindo permissões de leitura/escrita (especialmente em compartilhamentos como `tmp` e `ADMIN$`).
- **Atualizar o Samba para versões suportadas** e desabilitar protocolos legados inseguros (SMBv1).
- **Segmentar a rede e restringir as portas `139/tcp` e `445/tcp` por firewall**, liberando apenas para hosts autorizados.
- **Monitorar eventos de logon e acesso a compartilhamentos** para detectar múltiplas falhas seguidas de autenticação bem-sucedida.

---

**Status da etapa:** Concluída e validada manualmente.
