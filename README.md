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

---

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

**Mitigações:**
1. Trocar FTP por SFTP / FTPS
2. Remover / trocar credenciais padrão
3. Exigir senha forte + MFA
4. Bloquear IP após tentativas erradas (Fail2ban)
5. Desabilitar contas anônimas e desnecessárias
6. Monitorar logs de autenticação
7. Restringir acesso por firewall

---

## 📝 Cenário 2 - DVWA (Formulário Web)

**Serviço:** DVWA - `http://192.168.56.101/dvwa`
**Página:** `Vulnerability: Brute Force`
**Nível de segurança:** `Low`

**Metodologia:**
1. Acesso ao DVWA pelo Firefox do Kali
2. Login no painel e ajuste para nível Low
3. Análise do formulário de login
4. Teste manual com credencial inválida - erro retornado, mas permitiu nova tentativa imediata
5. Teste automatizado de autenticação com listas próprias

**Resultado:**
O teste automatizado identificou credencial válida para o formulário web, comprovando que o formulário em nível Low não possui proteção contra tentativas repetidas.

**Análise:**
No nível Low, o formulário não possuía:
- Captcha
- Bloqueio por tentativas
- MFA
- Delay entre tentativas

**Impacto:**
Em site real, um formulário assim permitiria testar milhares de combinações até encontrar uma conta válida.

**Mitigações:**
1. Captcha / reCAPTCHA
2. Bloqueio temporário após X tentativas
3. MFA
4. Rate Limit por IP
5. Senha forte
6. Log e alerta para tentativas em massa
7. WAF

---

## 📝 Cenário 3 - SMB - Password Spraying + Enumeração

**Serviço:** SMB - Porta `445/tcp`
**Alvo:** `192.168.56.101`

**Metodologia:**
1. Enumeração de usuários do serviço SMB para identificar contas existentes
2. Teste de Password Spraying com senha comum em vários usuários
3. Análise do resultado e validação

**Resultado:**
O teste identificou contas com senha fraca / comum, comprovando que o serviço permitia tentativas em vários usuários sem bloqueio eficiente.

**Análise:**
O serviço não possuía:
- Bloqueio inteligente por IP
- MFA
- Política de senha forte
- Monitoramento de tentativas distribuídas

**Impacto:**
Um atacante poderia obter acesso a compartilhamentos de arquivos e usar a conta para se mover dentro da rede.

**Mitigações:**
1. Política de senha forte e troca de senhas padrão
2. MFA
3. Bloqueio de conta inteligente
4. Desabilitar SMBv1 e contas desnecessárias
5. Restringir SMB por firewall
6. Monitorar logs de autenticação

---

## 📚 O que foi aprendido

- Montagem de laboratório isolado em VirtualBox
- Reconhecimento de serviços de rede
- Como funcionam testes automatizados de autenticação (FTP, Web e SMB)
- Diferença entre Brute Force e Password Spraying
- Como interpretar resultados de auditoria
- Como escrever mitigações reais para um relatório de segurança

## 🔒 Conclusão

O teste comprovou que a ausência de controle de tentativas + credencial fraca torna qualquer serviço vulnerável. A correção não é só trocar a senha, mas aplicar defesa em camadas: senha forte, MFA, bloqueio, monitoramento e criptografia.

## 👨‍💻 Autor

Projeto desenvolvido como parte do Bootcamp Santander Cibersegurança - DIO.
