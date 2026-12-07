# Medidas de mitigação

## FTP
- Preferir SFTP ou FTPS.
- Desabilitar FTP quando não for necessário.
- Restringir origens por firewall.
- Utilizar contas individuais e senhas fortes.

## Aplicações Web
- Limitar tentativas e aplicar atrasos progressivos.
- Adotar MFA quando possível.
- Monitorar tentativas suspeitas.
- Proteger sessões e utilizar tokens CSRF.
- Manter aplicação e dependências atualizadas.

## SMB
- Restringir portas 139/445 às redes necessárias.
- Desabilitar SMBv1 quando possível.
- Revisar permissões e acessos anônimos.
- Monitorar falhas de autenticação.
- Manter Samba e sistemas atualizados.
