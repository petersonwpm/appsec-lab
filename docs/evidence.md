# Registro de evidências

Este registro resume as evidências que acompanham o desafio básico de autenticação. Os testes ocorreram no laboratório controlado; credenciais e cookies não são armazenados neste documento.

Os testes FTP e DVWA usaram as mesmas wordlists: `users.txt` contém `user`, `msfadmin`, `admin` e `root`; `passwds.txt` contém `123456`, `password`, `qwerty`, `msfadmin` e `102030`. Cada teste cobriu 20 combinações.

## Reconhecimento Nmap — Metasploitable 2

Alvo: `10.10.10.30`.

```bash
nmap -sV -O 10.10.10.30
```

O resultado identificou FTP em `21/tcp` como vsftpd 2.3.4 e em `2121/tcp` como ProFTPD 1.3.1; SMB foi identificado em `139/tcp` e `445/tcp` como Samba. O README registra a tabela completa das portas reportadas.

## Autenticação FTP — Metasploitable 2

Usei as mesmas wordlists do teste DVWA: `users.txt` (4 entradas) e `passwds.txt` (5 entradas), totalizando 20 combinações; executei:

```bash
medusa -h 10.10.10.30 -U users.txt -P passwds.txt -M ftp -t 6
```

O Medusa encontrou uma credencial fraca/padrão associada ao usuário `msfadmin`. Validei manualmente a autenticação no FTP: o servidor respondeu `331 Please specify the password` e depois `230 Login successful`. A senha foi omitida desta evidência.

## Formulário DVWA

Alvo: `https://dvwa.lab.test`, caminho `/vulnerabilities/brute/`, security level `Low`. Usei as mesmas wordlists do teste FTP, com quatro nomes de usuário e cinco senhas (20 combinações). O comando final foi:

```bash
medusa -s -h dvwa.lab.test -U users.txt -P passwds.txt -M web-form \
  -m FORM-DATA:"GET?username=&password=&Login=Login" \
  -m FORM:"vulnerabilities/brute/" \
  -m DENY-SIGNAL:"Username and/or password incorrect." \
  -m CUSTOM-HEADER:"Cookie: PHPSESSID=$PHPSESSID; security=low"
```

Antes de executar, defini `$PHPSESSID` no ambiente local com o cookie vigente. Seu valor não deve ser gravado no histórico, em exemplos ou em arquivos do repositório. O Medusa encontrou uma credencial fraca; validei manualmente no navegador e vi a mensagem `Welcome to the password protected area admin`.

### Tentativas e correções

- O sinal de falha padrão do Medusa (`Login incorrect`) não correspondia à mensagem retornada pelo DVWA (`Username and/or password incorrect.`). Por isso, tentativas inválidas foram inicialmente marcadas como possíveis sucessos. Configurei o texto de falha real com `-m DENY-SIGNAL:...`.
- Na primeira montagem, passei `DENY-SIGNAL` usando `>` (redirecionamento do shell), em vez do argumento de módulo `-m`.
- Também comecei com valores estáticos nos campos do template. Para a injeção das wordlists, os campos precisam estar vazios: `username=&password=`.
- O módulo `web-form` procura um sinal textual na resposta HTML; não interpreta o DOM nem conhece a lógica da aplicação. Status HTTP 200 sozinho não distingue autenticação válida de inválida.
- Tratei uma linha `ACCOUNT FOUND` como indicação a confirmar. A validação manual no navegador, que exibiu a mensagem da área protegida, confirmou o resultado.

A captura [`../images/dvwa-auth-success.png`](../images/dvwa-auth-success.png) mostra a mensagem de sucesso. Não há cookie nem senha nela.

## SMB anônimo — Metasploitable 2

Alvo: `10.10.10.30`. A enumeração dos shares aceitou sessão anônima e listou `print$`, `tmp`, `opt`, `IPC$` e `ADMIN$`. O servidor se identificou como Samba 3.0.20-Debian, no workgroup `WORKGROUP`, com o nome `METASPLOITABLE`.

```bash
smbclient -L //10.10.10.30 -N
```

Também entrei anonimamente no share `tmp`. Na raiz, `ls` listou os conteúdos. Tentei listar `orbit-msfadmin` e `gconfd-msfadmin`, mas ambas as tentativas retornaram `NT_STATUS_ACCESS_DENIED`.

```bash
smbclient //10.10.10.30/tmp -N
```

Na raiz de `tmp`, enviei `/etc/hostname` com `put`, criando `appsec-write-test.txt`, e depois baixei o arquivo com `get`. Isso confirmou permissão anônima de listar, ler e escrever (L/R/W) na raiz desse share. O arquivo de teste `appsec-write-test.txt` foi removido; o share ficou limpo e desconectado. Esse resultado se limita à raiz de `tmp`; não avalia permissões nos demais shares nem nos diretórios internos.

A conexão RPC anônima também foi aceita. Dentro do `rpcclient`, `enumdomusers` retornou uma lista de usuários incorporada a `users.txt`, mantendo os quatro candidatos originais (`user`, `msfadmin`, `admin` e `root`). Normalizei a lista com `sort -u` para remover duplicatas.

```bash
rpcclient -U "" -N 10.10.10.30
```

No prompt do `rpcclient`, executei `enumdomusers`. Depois, normalizei `users.txt` com:

```bash
sort -u users.txt -o users.txt
```

### Password spraying SMB autenticado

Usei a lista de usuários ampliada pela enumeração RPC, preservando os quatro candidatos originais, e `passwds.txt`. As primeiras execuções não foram conclusivas porque `passwds.txt` estava vazio; após corrigir o arquivo, executei:

```bash
medusa -s -M smbnt -h 10.10.10.30 -U users.txt -P passwds.txt -O smb.log
```

O Medusa reportou `SUCCESS (ADMIN$ - Access Allowed)` para as contas `msfadmin` e `user`. As senhas foram omitidas deste registro.

Validei manualmente uma das contas no share `ADMIN$`:

```bash
smbclient //10.10.10.30/ADMIN$ -U msfadmin
```

O servidor aceitou as credenciais e abriu o prompt `smb: \>`. No entanto, `ls` retornou `NT_STATUS_NETWORK_ACCESS_DENIED`. Assim, a autenticação foi aceita, mas a listagem do conteúdo foi negada; isso não demonstra acesso aos arquivos nem privilégios administrativos completos.
