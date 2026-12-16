# Dio-lab-brute-force-medusa
Laboratório prático de auditoria de autenticação com Kali Linux e Medusa em ambiente isolado (Metasploitable 2). Bootcamp Santander Cibersegurança - DIO. Foco em testes de FTP, análise de resultados e mitigações de defesa.
# dio-lab-brute-force-medusa

**Bootcamp Santander - Cibersegurança | DIO**

Laboratório prático de auditoria de autenticação com Kali Linux e Medusa em ambiente isolado com Metasploitable 2.

> ⚠️ **Aviso Legal:** Todos os testes foram realizados apenas em ambiente próprio, isolado e para fins educacionais. Não utilize em sistemas sem autorização expressa do proprietário.

## 🎯 Objetivo

Entender como funcionam os testes automatizados de autenticação, por que credenciais fracas são perigosas e quais controles de defesa impedem esse tipo de ataque.

## 🛠️ Ambiente Utilizado

| Máquina | Função | IP |
| --- | --- | --- |
| Kali Linux | Máquina atacante / auditoria | 192.168.56.x |
| Metasploitable 2 | Máquina alvo vulnerável | 192.168.56.101 |

- **Virtualização:** VirtualBox
- **Rede:** Host-Only (VirtualBox Host-Only Ethernet Adapter) - isolada da rede real
- **Ferramentas:** Kali Linux, Medusa, Nmap

## ⚙️ Configuração do Lab

1. Importadas as VMs Kali e Metasploitable 2 no VirtualBox
2. Ambas configuradas em rede Host-Only, na mesma rede
3. Snapshot criado antes dos testes
4. Conectividade validada com ping:
   `17 packets transmitted, 17 received, 0% packet loss`

## 📝 Cenário 1 - FTP

**Serviço identificado:** Porta `21/tcp` - `vsftpd 2.3.4`

**Metodologia:**
1. Validação de conectividade com o alvo
2. Reconhecimento do serviço ativo na porta 21
3. Teste manual de login com credencial inválida - retorno `Login failed`
4. Teste automatizado de autenticação com listas próprias de usuários e senhas comuns

**Resultado:**
O teste identificou uma conta válida no serviço FTP:
- **Usuário:** `msfadmin`
- **Senha:** credencial fraca / padrão do ambiente de laboratório
- **Status:** `ACCOUNT FOUND [SUCCESS]`
- Validação manual posterior: `230 Login successful`

**Análise:**
O serviço não possuía proteção contra tentativas em massa, não tinha MFA e mantinha credencial padrão.

**Impacto:**
Em ambiente real, um invasor na mesma rede poderia obter acesso ao serviço de arquivos e usar isso como ponto inicial para outros ataques.

**Mitigações Recomendadas:**
1. Trocar FTP por SFTP / FTPS
2. Remover / trocar todas as credenciais padrão
3. Exigir senha forte + MFA
4. Bloquear IP após tentativas erradas (Fail2ban)
5. Desabilitar contas anônimas e desnecessárias
6. Monitorar logs de autenticação
7. Restringir acesso por firewall

## 📝 Cenário 2 - DVWA (Web)

**Objetivo:** Entender como a falta de proteção em formulário de login web permite testes automatizados.

**Mitigações:**
- Captcha / Rate Limit
- Bloqueio por tentativas
- MFA
- Senhas fortes

## 📝 Cenário 3 - SMB

**Objetivo:** Entender o conceito de Password Spraying - testar uma senha comum em vários usuários para evitar bloqueio.

**Mitigações:**
- Política de senha forte
- Bloqueio de conta inteligente
- MFA
- Monitoramento de logs do Active Directory / Samba

## 📚 O que foi aprendido

- Montagem de laboratório isolado em VirtualBox
- Reconhecimento de serviços de rede
- Como funcionam testes automatizados de autenticação
- Como interpretar resultados de auditoria
- Como escrever mitigações reais para um relatório de segurança

## 🔒 Conclusão

O teste comprovou que a ausência de controle de tentativas + credencial fraca torna o serviço vulnerável. A correção não é só trocar a senha, mas aplicar defesa em camadas: senha forte, MFA, bloqueio, monitoramento e criptografia.

## 👨‍💻 Autor

Projeto desenvolvido como parte do Bootcamp Santander Cibersegurança - DIO.
