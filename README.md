# Análise de vulnerabilidades de autenticação com Kali Linux e Medusa

> Bootcamp Santander Cibersegurança do Zero à Prática | DIO

## Sobre o projeto

Este projeto foi desenvolvido a partir das atividades práticas guiadas do bootcamp, com o objetivo de compreender como senhas fracas e configurações inadequadas de autenticação podem comprometer a segurança de diferentes serviços.

Reproduzi os exercícios em meu próprio laboratório virtual, utilizando o Kali Linux e o Metasploitable 2. Além dos testes de autenticação, tive a oportunidade de solucionar um problema de rede durante a configuração do ambiente e analisar medidas que poderiam reduzir os riscos observados.

## Objetivos

- Configurar um ambiente virtual de aprendizagem em uma rede Host-only.
- Utilizar o Nmap para reconhecimento de serviços no laboratório.
- Compreender a força bruta baseada em listas de senhas e o password spraying.
- Avaliar os cenários de autenticação em FTP, DVWA e SMB.
- Documentar os resultados e propor medidas de prevenção e detecção.

## Ambiente de laboratório

| Componente | Finalidade |
| --- | --- |
| Windows | Sistema hospedeiro |
| VirtualBox | Virtualização das máquinas |
| Kali Linux | Máquina virtual de 64 bits, com 2048 MB de RAM |
| Metasploitable 2 | Máquina de 32 bits, intencionalmente vulnerável para aprendizagem |
| DVWA | Aplicação web vulnerável para exercícios de segurança |
| Nmap 7.99 | Reconhecimento de rede e serviços |
| Medusa 2.3 | Avaliação de autenticação no laboratório |

**Rede:** Host-only, utilizando o adaptador VirtualBox Host-Only Ethernet Adapter #2.

**Endereço do Metasploitable 2:** `192.168.223.3/24`.

O disco virtual original do Metasploitable 2 (`.vmdk`) foi anexado à controladora SATA do VirtualBox. Após a inicialização, utilizei o comando abaixo no Metasploitable para verificar a interface de rede e confirmar seu endereço IPv4:

```bash
ip a
```

![Máquinas virtuais em execução no VirtualBox](images/01-ambiente-virtualbox.webp.png)

![Configuração Host-only](images/02-rede-host-only.webp.png)

![Endereço IPv4 do Metasploitable 2](images/03-configuracao-ip.png.png)

A rede Host-only permite a comunicação entre as máquinas virtuais e o sistema hospedeiro sem conectar diretamente o ambiente vulnerável à rede física externa. Os testes deste projeto foram limitados às máquinas do laboratório.

## Atividades realizadas

### Reconhecimento com Nmap

Utilizei o Nmap no ambiente virtual para praticar o reconhecimento de serviços. Essa etapa ajuda a compreender quais recursos estão disponíveis em um sistema antes de realizar uma avaliação de segurança.

O reconhecimento foi direcionado exclusivamente ao endereço privado do Metasploitable 2, com detecção de versões dos serviços nas cinco portas selecionadas:

```bash
nmap -sV -p 21,22,80,445,139 192.168.223.3
```

- `-sV`: identifica os serviços e tenta determinar suas versões.
- `-p`: especifica as portas verificadas.
- O endereço IP pertence à máquina vulnerável do meu laboratório.

| Porta TCP | Estado | Serviço detectado | Versão reportada |
| --- | --- | --- | --- |
| 21 | Aberta | FTP | vsFTPd 2.3.4 |
| 22 | Aberta | SSH | OpenSSH 4.7p1 Debian 8ubuntu1 |
| 80 | Aberta | HTTP | Apache httpd 2.2.8 (Ubuntu) |
| 139 | Aberta | netbios-ssn | Samba smbd 3.X–4.X |
| 445 | Aberta | netbios-ssn | Samba smbd 3.X–4.X |

O Nmap identificou o host como ativo e concluiu o reconhecimento em 12,38 segundos. Os resultados indicam quais serviços estavam disponíveis nas portas verificadas; a identificação de uma porta aberta, isoladamente, não comprova uma vulnerabilidade.

![Reconhecimento de serviços e conexão FTP](images/04-nmap-ftp.webp.png)

### 1. Autenticação FTP

O primeiro cenário consistiu em avaliar a autenticação de um servidor FTP utilizando listas pequenas de usuários e senhas de teste. O objetivo foi observar como credenciais fracas ou padrão podem comprometer um serviço.

Preparei dois arquivos de texto simples: `users.txt`, contendo quatro nomes de usuários candidatos, e `pass.txt`, contendo quatro senhas de teste. As listas foram criadas manualmente no Kali Linux, com um valor por linha.

O Medusa foi utilizado com seu módulo FTP para avaliar as combinações no serviço local. O registro de execução apresentou `ACCOUNT FOUND` e `[SUCCESS]`.

No meu laboratório, o Medusa identificou uma credencial válida no serviço vsFTPd 2.3.4. Em seguida, realizei uma autenticação manual pelo cliente FTP para verificar o resultado.

| Item | Resultado observado |
| --- | --- |
| Serviço | FTP |
| Versão identificada | vsFTPd 2.3.4 |
| Usuários candidatos | 4 |
| Senhas candidatas | 4 |
| Resultado do Medusa | Identificação de uma credencial válida |
| Validação manual | Resposta `230 Login successful` |

A saída do Medusa demonstrou a identificação de uma combinação válida; a resposta do cliente FTP comprovou que a autenticação foi efetivamente aceita pelo servidor. Como a máquina é intencionalmente vulnerável, o resultado não representa acesso a um sistema real de terceiros.

![Resultado do teste de autenticação FTP](images/05-ftp-resultado.webp.png)

![Validação manual da autenticação FTP](images/06-ftp-validacao.webp.png)

**Análise defensiva:** credenciais padrão devem ser substituídas antes de qualquer uso em produção; serviços de transferência devem ser protegidos por controles de acesso, monitoramento e protocolos criptografados.

### 2. Autenticação web — DVWA

No segundo cenário, acompanhei e reproduzi a prática de avaliação de um formulário de autenticação da DVWA.

Essa atividade mostrou a importância de proteger formulários de login contra sucessivas tentativas automatizadas. A segurança não depende apenas da interface, mas também dos controles implementados pelo servidor.

**Resultado observado:** a aplicação apresentou a mensagem `Login failed` durante uma tentativa de acesso. No teste automatizado, o Medusa apresentou avisos de configuração e sinalizou resultados que exigiam validação manual. Em seguida, confirmei uma sessão autenticada como usuário administrador diretamente no navegador.

![Tentativa de autenticação malsucedida na DVWA](images/07-dvwa-login-failed.webp.png)

![Registro da execução do Medusa na DVWA](images/08-dvwa-medusa.webp.png)

![Sessão autenticada na DVWA](images/09-dvwa-login-success.webp.png)

**Validação do acesso:** após a atividade prática, confirmei a autenticação diretamente no navegador, acessando a página interna da DVWA como usuário administrador.

**Análise defensiva:** limitar tentativas de autenticação, monitorar falhas de login, aplicar autenticação multifator quando disponível e utilizar HTTPS em ambientes reais.

### 3. Password spraying — SMB

No terceiro cenário, reproduzi a atividade guiada de password spraying em SMB.

Diferentemente de uma abordagem que concentra várias tentativas de senha em uma única conta, o password spraying envolve a tentativa de uma senha comum em diferentes contas. Isso evidencia os riscos de senhas previsíveis e compartilhadas entre usuários.

**Resultado observado:** a etapa de enumeração exibiu nomes de contas e seus identificadores relativos (RID). Preparei arquivos específicos com usuários candidatos e senhas de teste para a atividade SMB.

![Enumeração de contas no serviço SMB](images/10-smb-enumeracao.webp.png)

**Aprendizado:** durante a prática guiada, utilizei a enumeração para identificar as contas existentes e seus respectivos RIDs. A partir dessas informações, compreendi como selecionar contas de teste e avaliar, em laboratório, a exposição a senhas previsíveis por meio do password spraying.

**Análise defensiva:** restringir a exposição de SMB a redes autorizadas, evitar senhas comuns, revisar a exposição de informações sobre contas e monitorar falhas de autenticação distribuídas entre usuários.

## Problemas encontrados e soluções

Durante a configuração do Metasploitable 2, encontrei o seguinte erro ao iniciar a máquina virtual:

```text
VERR_INTNET_FLT_IF_NOT_FOUND
```

O VirtualBox não conseguia vincular a máquina virtual ao adaptador Host-only selecionado.

**Diagnóstico e resolução:**

1. Verifiquei as propriedades do adaptador de rede no Windows.
2. Confirmei que o driver VirtualBox NDIS6 Bridged Networking Driver estava habilitado.
3. Tentei desabilitar e reabilitar o adaptador.
4. Criei um novo adaptador Host-only no gerenciador de redes do VirtualBox.
5. Selecionei o novo adaptador (#2) na configuração da máquina virtual.
6. Consegui inicializar o Metasploitable 2.

![Erro de inicialização do adaptador Host-only](images/11-erro-virtualbox.webp.png)

A criação do novo adaptador resolveu o problema de inicialização. Posteriormente, consegui estabelecer comunicação entre o Kali Linux e o Metasploitable 2, como demonstrado pela conexão FTP.

## Recomendações de segurança

| Risco identificado nos cenários estudados | Medida recomendada |
| --- | --- |
| Credenciais fracas ou padrão | Substituir senhas padrão por senhas fortes e únicas. |
| Tentativas repetidas de autenticação | Limitar tentativas de login e aplicar atrasos progressivos ou bloqueios temporários. |
| Comprometimento de credenciais | Adotar autenticação multifator (MFA) nos serviços compatíveis. |
| Força bruta e password spraying | Monitorar falhas de autenticação e identificar padrões suspeitos, inclusive tentativas distribuídas entre várias contas. |

## Resumo dos resultados e evidências

| Etapa | Resultado documentado |
| --- | --- |
| Ambiente virtual | Kali e Metasploitable 2 iniciados; rede Host-only configurada |
| Reconhecimento | Cinco portas abertas identificadas, com registro das versões reportadas |
| FTP | Credencial de laboratório identificada e acesso confirmado |
| DVWA | Falha de login e acesso autenticado confirmados no navegador |
| SMB | Enumeração de contas comprovada e prática guiada de password spraying |
| Troubleshooting | Inicialização restabelecida após a criação de um novo adaptador Host-only |

## Conclusão

A realização deste projeto me permitiu compreender, na prática, como diferentes serviços podem apresentar falhas de autenticação e como ferramentas de cibersegurança auxiliam na identificação dessas fragilidades.

Além dos testes em FTP, DVWA e SMB, desenvolvi habilidades de configuração de ambientes virtuais, reconhecimento de serviços e resolução de problemas técnicos.

Essa experiência contribuiu para o meu desenvolvimento na área de cibersegurança, ampliando minha compreensão sobre técnicas ofensivas e a importância das medidas de prevenção e proteção.

## Referências

**Material de estudo:** aulas e materiais do desafio do bootcamp Santander Cibersegurança do Zero à Prática (DIO).

**Documentação oficial das ferramentas utilizadas:**
- [Kali Linux — Medusa](https://www.kali.org/tools/medusa/) — documentação da ferramenta de auditoria de autenticação.
- [Nmap — Reference Guide](https://nmap.org/book/man.html) — manual oficial de reconhecimento de rede e serviços.
- [Rapid7 — Metasploitable 2](https://docs.rapid7.com/metasploit/metasploitable-2/) — documentação do ambiente vulnerável.
- [DVWA — Repositório oficial](https://github.com/digininja/DVWA) — documentação da aplicação web.
- [Oracle VirtualBox — Host-only Networking](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html) — documentação sobre redes virtuais.

---

Projeto educacional desenvolvido durante as atividades do bootcamp.
