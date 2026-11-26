# Projeto de Auditoria de Segurança – DIO

## 1. Apresentação

Projeto prático desenvolvido como atividade educacional da DIO, utilizando um laboratório virtual para estudar reconhecimento de serviços e identificação de vulnerabilidades.

## 2. Objetivos

- Configurar um laboratório isolado.
- Realizar reconhecimento de portas e serviços.
- Analisar os serviços FTP e SMB.
- Avaliar mecanismos de autenticação Web.
- Documentar vulnerabilidades e recomendações.

## 3. Ambiente utilizado

| Componente | Configuração |
|---|---|
| Sistema principal | Windows 11 |
| Virtualização | VirtualBox |
| Máquina de auditoria | Kali Linux |
| Máquina vulnerável | Metasploitable 2 |
| Aplicação Web | DVWA |
| Rede | Host-Only |

### Endereçamento IP

- Kali Linux: 192.168.147.132
- Metasploitable 2: 192.168.147.128

## 4. Ferramentas utilizadas

- Nmap
- Medusa
- smbclient
- DVWA
- Git
- GitHub

## 5. Auditoria FTP

Foi identificado o serviço vsFTPd 2.3.4 na porta 21/TCP.

Foi utilizado o Medusa para verificar a autenticação FTP em ambiente controlado.

**Resultado:** foi identificada uma credencial válida para uma conta do laboratório. O valor da senha foi ocultado nas evidências.

**Risco identificado:** utilização de credenciais previsíveis.

**Recomendação:** utilizar senhas fortes, restringir acessos e monitorar tentativas de autenticação.

## 6. Auditoria SMB

Foram identificadas as portas 139/TCP e 445/TCP, associadas ao serviço Samba 3.0.20-Debian.

### Resultados

- Acesso anônimo permitido.
- Listagem de compartilhamentos sem autenticação.
- Acesso ao conteúdo do compartilhamento tmp.
- Protocolo SMBv1 habilitado.
- Assinatura SMB desabilitada.

**Recomendações:**

- Desabilitar SMBv1.
- Restringir acessos anônimos.
- Revisar permissões dos compartilhamentos.
- Habilitar assinatura SMB quando aplicável.

## 7. Auditoria Web – DVWA

Foi utilizada a aplicação Damn Vulnerable Web Application (DVWA), com nível de segurança Low.

### Módulo Brute Force

Foram realizados testes manuais no formulário de autenticação.

**Resultados observados:**

- Envio de formulário vazio.
- Envio de credenciais inválidas.
- Mensagem apresentada: Username and/or password incorrect.
- Ausência de bloqueio, CAPTCHA ou atraso perceptível nos testes realizados.

**Conclusão:** não foram observados mecanismos visíveis de limitação de tentativas durante os testes realizados.

**Recomendações:**

- Implementar limitação de tentativas.
- Aplicar intervalos progressivos entre falhas.
- Monitorar tentativas de autenticação.
- Adotar mecanismos adicionais de proteção.

## 8. Evidências

Os resultados estão armazenados no diretório results/.

Arquivos disponíveis:

- reconhecimento.txt
- servicos-detalhados.txt
- auditoria-ftp.txt
- auditoria-smb.txt
- reconhecimento-smb.txt
- compartilhamentos-smb.txt

As evidências foram organizadas para documentação, com credenciais sensíveis ocultadas.

## 9. Conclusão

O laboratório proporcionou experiência prática em reconhecimento de serviços, análise de autenticação e identificação de configurações inseguras.

As atividades permitiram estudar configurações vulneráveis relacionadas aos serviços FTP, SMB e à aplicação Web DVWA.

## 10. Repositório

Projeto disponível em:

https://github.com/gilpc/projeto-auditoria-seguranca-dio

**Projeto desenvolvido exclusivamente para fins educacionais, em ambiente virtual controlado.**
