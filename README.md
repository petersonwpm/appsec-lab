# AppSec Lab

Ambiente de aprendizado prático em segurança de aplicações e testes de invasão.

A infraestrutura e a automação do laboratório ficam no projeto [`../appsec-env`](../appsec-env). Este repositório registra a adaptação de um desafio básico de autenticação ao ambiente existente, sem substituir sua arquitetura.

## Desafio básico de autenticação

Meu objetivo foi praticar reconhecimento e testar autenticação com wordlists em serviços do laboratório. Registrei abaixo o que executei e validei manualmente. Os testes foram feitos somente no ambiente controlado.

### Reconhecimento do Metasploitable 2

Executei o reconhecimento contra `10.10.10.30`:

```bash
nmap -sV -O 10.10.10.30
```

O Nmap reportou, entre outros serviços, FTP nas portas 21 e 2121 e SMB nas portas 139 e 445. A identificação reportada foi:

| Porta | Serviço | Identificação reportada |
|---:|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 22 | SSH | OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0) |
| 23 | Telnet | Linux telnetd |
| 25 | SMTP | Postfix smtpd |
| 53 | DNS | ISC BIND 9.4.2 |
| 80 | HTTP | Apache httpd 2.2.8 ((Ubuntu) DAV/2) |
| 111 | RPC | rpcbind 2 (RPC #100000) |
| 139 | SMB | Samba smbd 3.X - 4.X (workgroup: WORKGROUP) |
| 445 | SMB | Samba smbd 3.X - 4.X (workgroup: WORKGROUP) |
| 512 | exec | netkit-rsh rexecd |
| 513 | login | Identificação de versão não reportada |
| 514 | tcpwrapped | Identificação de versão não reportada |
| 1099 | Java RMI | GNU Classpath grmiregistry |
| 1524 | bindshell | Metasploitable root shell |
| 2049 | NFS | 2-4 (RPC #100003) |
| 2121 | FTP | ProFTPD 1.3.1 |
| 3306 | MySQL | MySQL 5.0.51a-3ubuntu5 |
| 5432 | PostgreSQL | PostgreSQL DB 8.3.0 - 8.3.7 |
| 5900 | VNC | VNC (protocol 3.3) |
| 6000 | X11 | Access denied |
| 6667 | IRC | UnrealIRCd |
| 8009 | AJP | Apache Jserv (Protocol v1.3) |
| 8180 | HTTP | Apache Tomcat/Coyote JSP engine 1.1 |

A identificação do sistema operacional estimou Linux da família de kernel 2.6.X.

### Teste FTP com Medusa

Usei `users.txt` (4 usuários) e `passwds.txt` (5 senhas), totalizando 20 combinações, no serviço FTP da porta 21:

```bash
medusa -h 10.10.10.30 -U users.txt -P passwds.txt -M ftp -t 6
```

O parâmetro `-t 6` configura seis threads. O Medusa encontrou uma credencial fraca/padrão para `msfadmin`; não publico a senha. Validei manualmente o acesso FTP e recebi `230 Login successful`.

O teste FTP e o teste DVWA usaram as mesmas wordlists: `users.txt` contém `user`, `msfadmin`, `admin` e `root`; `passwds.txt` contém `123456`, `password`, `qwerty`, `msfadmin` e `102030`. Cada teste cobriu 20 combinações.

### Teste do formulário DVWA

Também testei o formulário em `https://dvwa.lab.test/vulnerabilities/brute/`. O nível de segurança do DVWA estava em `Low`. Usei as mesmas wordlists do teste FTP: quatro nomes de usuário e cinco senhas, totalizando 20 combinações. O Medusa identificou uma credencial fraca, e confirmei manualmente no navegador que a autenticação abriu a área protegida, que exibiu `Welcome to the password protected area admin`.

O comando final usou a variável de ambiente `$PHPSESSID`, definida na sessão local, sem registrar o valor do cookie:

```bash
medusa -s -h dvwa.lab.test -U users.txt -P passwds.txt -M web-form \
  -m FORM-DATA:"GET?username=&password=&Login=Login" \
  -m FORM:"vulnerabilities/brute/" \
  -m DENY-SIGNAL:"Username and/or password incorrect." \
  -m CUSTOM-HEADER:"Cookie: PHPSESSID=$PHPSESSID; security=low"
```

### O que aprendi ajustando o teste

No começo, o Medusa marcou tentativas inválidas como possíveis sucessos. O sinal de falha padrão (`Login incorrect`) não correspondia ao texto que o DVWA realmente devolvia (`Username and/or password incorrect.`). O módulo `web-form` usa um texto de falha encontrado no HTML de resposta; ele não interpreta o DOM nem entende sozinho o resultado semântico da aplicação.

Também passei `DENY-SIGNAL` com redirecionamento de shell (`>`) em vez de configurá-lo como parâmetro do Medusa com `-m`. Em outra tentativa, deixei valores estáticos nos campos do `FORM-DATA`, então eles não estavam vazios para receber os valores das wordlists. Corrigi o template para `username=&password=` e passei cada opção do módulo com `-m`.

Aprendi a não tratar o status HTTP 200, por si só, como prova de autenticação: tanto uma tentativa válida quanto uma inválida podem retornar 200. Preciso interpretar o conteúdo da resposta e validar manualmente qualquer sucesso reportado. Neste caso, o resultado do Medusa foi confirmado no navegador.

As evidências e os detalhes reproduzíveis estão em [`docs/evidence.md`](docs/evidence.md). A captura da validação do DVWA está em [`images/dvwa-auth-success.png`](images/dvwa-auth-success.png).
