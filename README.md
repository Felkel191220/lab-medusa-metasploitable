# Laboratório de Força Bruta com Medusa — Metasploitable 2

## Objetivo
Realizar reconhecimento de rede e testes de autenticação por força bruta (FTP, SMB e SSH) contra uma máquina vulnerável de laboratório (Metasploitable 2, IP 192.168.0.9), utilizando as ferramentas **Nmap** e **Medusa**.

## Ambiente
- Atacante: Kali Linux (VirtualBox)
- Alvo: Metasploitable 2 — 192.168.0.9
- Ferramentas: Nmap 7.99, Medusa 2.3

## Etapas realizadas

### 1. Reconhecimento com Nmap
A varredura identificou os serviços FTP na porta 21 e SSH na porta 22 no alvo `192.168.0.9`:

![Reconhecimento com Nmap](images/1000859655.jpg)

### 2. Ataque de força bruta via FTP
O Medusa realizou a tentativa de autenticação FTP usando o usuário `msfadmin` e encontrou a credencial válida:

- Usuário: `msfadmin`
- Senha: `msfadmin`

### 3. Ataque de força bruta via SMB
O Medusa testou combinações de usuários e senhas no SMB. A credencial `msfadmin/msfadmin` foi identificada como válida:

![Ataque Medusa no SMB](images/1000859657.jpg)

### 4. Ataque de força bruta via SSH
O Medusa confirmou a credencial válida no serviço SSH:

- Usuário: `msfadmin`
- Senha: `msfadmin`

![Ataque Medusa no SSH](images/1000859659.jpg)

## Conclusão
O laboratório demonstrou com sucesso o fluxo completo de um teste de força bruta: reconhecimento de serviços ativos com Nmap, seguido da tentativa de autenticação em três protocolos distintos (FTP, SMB e SSH) usando Medusa. Em todos os casos, a credencial fraca **msfadmin/msfadmin** foi identificada, reforçando a importância de políticas de senha robustas e desativação de contas padrão em ambientes de produção.
