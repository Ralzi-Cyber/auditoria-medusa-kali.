# Auditoria de Autenticação com Kali Linux, Medusa, DVWA e Metasploitable 2

> **Projeto educacional em laboratório isolado.** Execute os testes somente em máquinas virtuais próprias ou com autorização formal. Não utilize os comandos contra sistemas públicos, corporativos ou de terceiros.

## 1. Objetivo

Documentar uma prática de laboratório sobre reconhecimento de serviços, enumeração SMB e avaliação controlada de mecanismos de autenticação usando Kali Linux, Nmap, Medusa, smbclient e DVWA.

## 2. Ambiente

| Componente | Função |
|---|---|
| Kali Linux | Estação de auditoria |
| Metasploitable 2 | Máquina vulnerável de laboratório |
| DVWA | Aplicação web de treinamento |
| VirtualBox | Virtualização |
| Nmap | Reconhecimento de portas e serviços |
| Medusa | Auditoria de autenticação |
| smbclient / Enum4linux | Enumeração SMB |

### Topologia

```text
          VirtualBox — Host-Only
┌────────────────────┐       ┌────────────────────────┐
│ Kali Linux         │       │ Metasploitable 2       │
│ Nmap / Medusa      ├──────►│ DVWA / SMB / FTP       │
│                    │       │ 192.168.56.102         │
└────────────────────┘       └────────────────────────┘
```

O endereço `192.168.56.102` foi observado na captura de tela enviada. Confirme o IP atual com `ip -br a` no Kali e `ifconfig` no Metasploitable, pois ele pode mudar.

## 3. Preparação e conectividade

No Kali:

```bash
ip -br a
ping -c 4 192.168.56.102
```

As duas VMs devem estar conectadas à mesma rede Host-Only do VirtualBox.

## 4. Reconhecimento com Nmap

```bash
nmap -sV -p 21,22,80,139,445 192.168.56.102
```

- `-sV`: tenta identificar serviços e versões.
- `-p`: limita o teste às portas especificadas.
- `21`: FTP; `22`: SSH; `80`: HTTP; `139` e `445`: NetBIOS/SMB.

**Resultado:** inserir a saída real do Nmap. Não presumir portas abertas ou versões sem registrar a execução.

## 5. Wordlists

Os arquivos `wordlists/users.txt` e `wordlists/pass.txt` são listas pequenas, criadas exclusivamente para o laboratório.

Criar as listas:

```bash
mkdir -p wordlists
printf "user\nmsfadmin\nadmin\nroot\n" > wordlists/users.txt
printf "123456\npassword\nqwerty\nmsfadmin\n" > wordlists/pass.txt
```

São exemplos didáticos, não listas abrangentes. Utilize apenas contas de teste criadas para o laboratório.

## 6. Cenário FTP — auditoria de autenticação

O FTP tradicional não oferece criptografia para proteger as credenciais em trânsito. Em ambientes reais, prefira SFTP ou FTPS.

Comando de exemplo no laboratório:

```bash
medusa -h 192.168.56.102 -U wordlists/users.txt -P wordlists/pass.txt -M ftp -t 4
```

- `-h`: host de laboratório.
- `-U`: arquivo de usuários.
- `-P`: arquivo de senhas.
- `-M ftp`: módulo FTP.
- `-t 4`: quatro tarefas concorrentes.

**Resultado real:** preencher com a saída obtida. Uma porta aberta ou banner FTP não comprova autenticação. Considere acesso confirmado somente quando o Medusa reportar credenciais válidas e o serviço confirmar o login.

## 7. Cenário Web — DVWA

A captura fornecida mostra o DVWA carregado em `http://192.168.56.102/dvwa/index.php`. Também exibe `Username: admin`, `Security Level: high` e `PHPIDS: disabled`.

Isso comprova que a interface estava acessível e que havia uma sessão autenticada no navegador. **Não comprova que o Medusa tenha descoberto a senha.**

Exemplo de comando trabalhado durante a aula:

```bash
medusa -h 192.168.56.102 -U wordlists/users.txt -P wordlists/pass.txt -M http \
-m PAGE:'/dvwa/login.php' \
-m FORM:'username=^USER^&password=^PASS^&Login=Login' \
-m FAIL='Login Failed' -t 2
```

- `PAGE`: caminho da página.
- `FORM`: campos enviados pelo formulário.
- `^USER^` e `^PASS^`: marcadores substituídos pelo Medusa.
- `FAIL`: texto que identifica falha.
- `-t 2`: duas tarefas concorrentes.

**Atenção:** confirme a sintaxe aceita pela versão instalada do módulo HTTP, os campos reais do formulário e o texto de erro. O DVWA pode utilizar cookies, tokens CSRF e controles de sessão; esse exemplo simples pode precisar de ajustes. Uma execução sem erro não comprova que o teste funcionou.

**Resultado real:** registrar a saída do terminal somente após executar e validar o teste.

## 8. Cenário SMB — enumeração de compartilhamentos

A captura de tela fornecida mostra o comando:

```bash
smbclient -L //192.168.56.102 -U msfadmin
```

A listagem exibida na imagem contém:

| Compartilhamento | Tipo mostrado |
|---|---|
| `print$` | Disk |
| `tmp` | Disk |
| `opt` | Disk |
| `IPC$` | IPC |
| `ADMIN$` | IPC |
| `msfadmin` | Disk |

A saída também identifica o grupo de trabalho `WORKGROUP`, o servidor `METASPLOITABLE` e uma referência ao Samba 3.0.20-Debian.

**Interpretação:** a captura comprova que o cliente SMB obteve uma listagem de compartilhamentos. Não comprova que todos permitem leitura ou escrita, nem que houve força bruta bem-sucedida.

Enumeração complementar:

```bash
enum4linux -a 192.168.56.102
```

Registre somente as informações efetivamente retornadas.

## 9. Password Spraying — conceito

Password Spraying consiste em testar uma senha de laboratório contra várias contas, em vez de testar muitas senhas contra uma única conta. A técnica também pode causar bloqueios de conta e gerar alertas; portanto, deve ter autorização, escopo e limites definidos.

Para esta entrega, documente o conceito e use apenas contas descartáveis criadas no laboratório. Confirme a disponibilidade do módulo SMB na versão instalada do Medusa antes de qualquer execução.

**Resultado real:** preencher após executar e validar. A listagem de compartilhamentos SMB da captura não é evidência de Password Spraying.

## 10. Resultados e evidências disponíveis

A captura enviada (`images/evidencia-dvwa-smb.webp`) mostra:

- DVWA acessível em `192.168.56.102`.
- Usuário exibido na interface: `admin`.
- Nível de segurança: `high`.
- PHPIDS: `disabled`.
- Comando `smbclient -L //192.168.56.102 -U msfadmin`.
- Compartilhamentos listados: `print$`, `tmp`, `opt`, `IPC$`, `ADMIN$` e `msfadmin`.
- Servidor `METASPLOITABLE`, grupo `WORKGROUP`.

### Evidências que ainda precisam ser adicionadas

- Saída real do Nmap.
- Saída real do Medusa no FTP.
- Saída real do Medusa no formulário DVWA, caso executado e validado.
- Saída real de enumeração adicional e Password Spraying SMB, caso executados.

Não foram inventadas saídas de terminal nem credenciais válidas. A documentação separa os fatos visíveis na captura dos testes que ainda precisam de evidência.

## 11. Recomendações de mitigação

### FTP
- Preferir SFTP ou FTPS.
- Desabilitar FTP quando desnecessário.
- Restringir origens por firewall.
- Usar contas individuais e senhas fortes.

### Aplicações Web
- Implementar limitação de tentativas e atrasos progressivos.
- Adotar MFA quando possível.
- Monitorar tentativas suspeitas.
- Proteger sessões e utilizar tokens CSRF.
- Evitar mensagens que revelem se uma conta existe.
- Manter aplicação e dependências atualizadas.

### SMB
- Restringir as portas 139 e 445 às redes necessárias.
- Desabilitar SMBv1 quando possível.
- Revisar permissões e acessos anônimos.
- Aplicar políticas de senha e monitorar falhas.
- Manter Samba e sistemas atualizados.

## 12. Conclusão

A prática permite compreender o papel do reconhecimento de serviços, da enumeração SMB e dos testes controlados de autenticação em uma avaliação de segurança. O Nmap ajuda a identificar a superfície de serviços; `smbclient` e Enum4linux permitem observar informações SMB expostas; e o Medusa demonstra como tentativas automatizadas podem ser utilizadas em auditorias autorizadas.

Uma porta aberta ou um compartilhamento listado não comprova, isoladamente, uma vulnerabilidade explorável. Os resultados precisam ser interpretados com cuidado e acompanhados de evidências reproduzíveis.

A atividade reforça a importância de senhas fortes, MFA, restrição de serviços, monitoramento e autorização explícita para qualquer teste de segurança.

## 13. Estrutura do repositório

```text
auditoria-medusa-kali/
├── README.md
├── wordlists/
│   ├── users.txt
│   └── pass.txt
├── images/
│   └── evidencia-dvwa-smb.webp
└── docs/
    └── mitigacoes.md
```

## 14. Referências

- Kali Linux — https://www.kali.org/
- DVWA — https://github.com/digininja/DVWA
- Medusa — http://www.foofus.net/jmk/medusa/medusa.html
- Nmap Book — https://nmap.org/book/
- Samba Documentation — https://www.samba.org/samba/docs/
- GitHub Docs — https://docs.github.com/
- GitHub Markdown — https://docs.github.com/pt/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax

---

**Autor:** Israel Patrício Berto da Silva  
**Formação:** Tecnologia em Redes de Computadores — IFRN  
**Área de estudo:** Redes de Computadores e Cibersegurança  
**Natureza:** Projeto educacional em laboratório virtual isolado.
