# Etapa 2 — Análise de Formulário Web (DVWA) e Comportamento do Medusa

> [← Etapa anterior: Ataque FTP](ataque-ftp.md) | [README principal](../README.md) | [Próxima etapa: Enumeração e Password Spraying SMB →](ataque-smb.md)

## 1. Objetivo

Avaliar a superfície web da aplicação **DVWA (Damn Vulnerable Web Application)** hospedada no Metasploitable 2, inspecionar a requisição de login no navegador e documentar o comportamento e as limitações observadas ao tentar automatizar testes no formulário com o módulo `http` do **Medusa v2.3**.

## 2. Ambiente Utilizado

| Item | Configuração |
|---|---|
| Máquina atacante | Kali Linux (`192.168.56.102`) |
| Máquina alvo | Metasploitable 2 (`192.168.56.101`) |
| Aplicação | DVWA (`http://192.168.56.101/dvwa/login.php`) |
| Ferramentas | Nmap 7.99, Firefox DevTools, Medusa v2.3 |
| Serviço / Porta | HTTP — `80/tcp` (`Apache httpd 2.2.8`) |

## 3. Verificação das Portas HTTP

Foi realizada a verificação das portas `8080` e `80` com o Nmap:

```bash
nmap -p 8080 192.168.56.101
nmap -p 80 192.168.56.101
```

- `8080/tcp`: `closed` (`http-proxy`)
- `80/tcp`: `open` (`http`)

![Verificação de portas HTTP no Metasploitable 2](../images/web-dvwa/nmap-portas-http.png)

## 4. Inspeção da Aplicação e da Requisição de Login

O acesso à aplicação foi confirmado via navegador em `http://192.168.56.101/dvwa/login.php`:

![Tela de login do DVWA](../images/web-dvwa/dvwa-login-tela.png)

Ao realizar um teste de login inválido usando o **Firefox DevTools (aba Network)**, observou-se:

- **Método e destino:** `POST` em `login.php`, seguido de redirecionamento `302` para `login.php`.
- **Parâmetros enviados no corpo (`Form data`):**
  - `username`
  - `password`
  - `Login=Login`
- **Indicador visual de falha:** a resposta renderizada exibe a mensagem `"Login failed"`.

![Inspeção da requisição POST no DVWA via DevTools](../images/web-dvwa/dvwa-requisicao-post-devtools.png)

## 5. Teste com o Módulo `http` do Medusa e Análise Crítica

Com base na sintaxe apresentada em materiais de referência mais antigos, foi executado o comando usando `-M http` com as opções `PAGE`, `FORM` e `FAIL`:

```bash
medusa -h 192.168.56.101 -U usuarios.txt -P senhas.txt -M http \
  -m PAGE:'/dvwa/login.php' \
  -m FORM:'username=^USER^&password=^PASS^&Login=Login' \
  -m 'FAIL=Login failed' -t 6
```

![Resultado do teste com módulo http no Medusa](../images/web-dvwa/medusa-http-resultados.png)

### Diagnóstico do comportamento observado

1. **Avisos de parâmetros inválidos:** o Medusa v2.3 exibiu `WARNING: Invalid method: PAGE.`, `WARNING: Invalid method: FORM.` e `WARNING: Invalid method: FAIL=Login failed.`.
2. **Falsos positivos em massa:** na sequência, a ferramenta marcou diversas combinações inválidas como `ACCOUNT FOUND: ... [SUCCESS]` (por exemplo, `msfadmin:senha123`, `admin:123456`, `user:123456`, `guest:123456`).
3. **Causa técnica identificada:** ao inspecionar os módulos disponíveis na versão instalada (`medusa -M http -q` vs. `medusa -M web-form -q`), verificou-se que:
   - O módulo **`http`** é destinado a autenticação HTTP (*Basic/Digest/NTLM*) e aceita parâmetros como `USER-AGENT`, `DIR`, `METHOD`, `AUTH` e `CUSTOM-HEADER` — não reconhecendo `PAGE`, `FORM` ou `FAIL`. Sem a condição de falha aplicada, o módulo interpreta a resposta HTTP válida do servidor como sucesso.
   - A automação de formulários HTML no Medusa v2.3 pertence ao módulo **`web-form`**, que utiliza parâmetros próprios (`USER-AGENT`, `FORM`, `DENY-SIGNAL`, `CUSTOM-HEADER`, `FORM-DATA`).

> [!IMPORTANT]
> **Rigor na validação de evidências:** embora o terminal tenha impresso mensagens `ACCOUNT FOUND`, os resultados foram classificados como **inconclusivos (falsos positivos)** por não representarem autenticações válidas no DVWA. Nunca se deve reportar a saída de uma ferramenta automatizada como vulnerabilidade confirmada sem validação manual e análise das mensagens de erro.

## 6. Recomendações de Mitigação

- **Implementar limitação de taxa (*rate limiting*) e bloqueio progressivo** no endpoint de login após tentativas falhas consecutivas.
- **Utilizar tokens anti-CSRF e proteção contra automação** (como atraso progressivo ou desafios anti-bot em fluxos críticos).
- **Aplicar políticas robustas de senhas e hash seguro** no armazenamento das credenciais (ex.: `bcrypt`, `Argon2id`).
- **Registrar logs detalhados de tentativas de autenticação** (IP de origem, *User-Agent*, usuário testado e horário) para detecção de anomalias.
- **Manter servidor web, PHP e aplicação atualizados**, além de proteger o tráfego com **HTTPS/TLS**.

---

**Status da etapa:** Análise executada; limitação de compatibilidade entre módulos do Medusa v2.3 documentada e falsos positivos devidamente descartados.
