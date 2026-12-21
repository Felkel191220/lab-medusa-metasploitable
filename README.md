# Laboratório de Força Bruta com Medusa — Metasploitable 2

## Objetivo
Realizar reconhecimento de rede e testes de autenticação por força bruta (FTP, SMB e SSH) contra uma máquina vulnerável de laboratório (Metasploitable 2, IP 192.168.0.9), utilizando as ferramentas **Nmap** e **Medusa**.

## Ambiente
- Atacante: Kali Linux (VirtualBox)
- Alvo: Metasploitable 2 — 192.168.0.9
- Ferramentas: Nmap 7.99, Medusa 2.3

## Etapas realizadas

### 1. Reconhecimento com Nmap e força bruta via FTP
Varredura de portas com Nmap (detecção das portas 21 e 22 abertas) seguida do ataque de força bruta via FTP com Medusa:

Credencial válida encontrada: **msfadmin / msfadmin**

![Medusa SSH](images/1000859659.jpg)

## Conclusão
O laboratório demonstrou com sucesso o fluxo completo de um teste de força bruta: reconhecimento de serviços ativos com Nmap, seguido da tentativa de autenticação em três protocolos distintos (FTP, SMB e SSH) usando Medusa. Em todos os casos, a credencial fraca **msfadmin/msfadmin** foi identificada, reforçando a importância de políticas de senha robustas e desativação de contas padrão em ambientes de produção.
