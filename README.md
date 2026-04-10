# ransomware-keylogger-simulation
Simulação prática de comportamentos de malware utilizando Python, incluindo ransomware e keylogger em ambiente controlado, com foco educacional em cibersegurança, análise de ameaças e medidas de defesa.

# 🔐 Projeto Prático: Simulação de Malware com Python

## 📌 Descrição do Desafio

Este projeto tem como objetivo implementar, documentar e compartilhar uma simulação controlada de comportamentos típicos de malwares utilizando Python.

A proposta é entender, na prática, como essas ameaças funcionam, além de estudar formas de prevenção e defesa.

> ⚠️ **Importante:** Todas as simulações foram realizadas em ambiente seguro e controlado, com fins exclusivamente educacionais.

---

## 🧪 Ransomware Simulado

### 🎯 Objetivo
Simular o comportamento de um ransomware, incluindo:
- Criação de arquivos de teste
- Criptografia dos arquivos
- Descriptografia dos arquivos
- Exibição de mensagem de “resgate”

### ⚙️ Funcionalidades
- Geração de chave criptográfica
- Criptografia de arquivos utilizando `Fernet`
- Script para recuperação (descriptografia)
- Mensagem simulando ataque

### 📸 Evidências

#### 📁 Arquivos antes da criptografia
![<img width="1606" height="994" alt="Senha" src="https://github.com/user-attachments/assets/f852cd0f-f00e-4e02-ad20-a2d4d45d58c6" />
)

#### 🔒 Arquivos criptografados
![<img width="1608" height="660" alt="Senha criptografada" src="https://github.com/user-attachments/assets/ee896f29-027e-40d1-b36b-033c2f73b548" />)

#### 🔓 Mensagem de Recuperação
![<img width="1605" height="665" alt="Informando que os arquivos foram criptografados" src="https://github.com/user-attachments/assets/ca4ad2f1-0e57-4073-ae69-aae57171034d" />)


#### 🔓 Arquivos recuperados
![<img width="1600" height="651" alt="Senha-descriptografada_1" src="https://github.com/user-attachments/assets/159d19cf-6b3e-470a-aea7-e6be56cfdefc" />)

---

## ⌨️ Keylogger Simulado

### 🎯 Objetivo
Simular a captura de teclas digitadas pelo usuário, demonstrando como esse tipo de malware pode coletar informações sensíveis.

### ⚙️ Funcionalidades
- Registro de teclas digitadas em arquivo `.txt`
- Execução em segundo plano (modo furtivo básico)
- Envio automático das informações por e-mail

- ### 📝 Exemplo de Captura

Abaixo está um exemplo do conteúdo gerado no arquivo de log:

[2026-04-10 10:32:15] [INFO] Início da captura de teclas

[2026-04-10 10:32:18] [INPUT]
u s e r : a d m i n
s e n h a : 1 2 3 4 5 6 [ENTER]

[2026-04-10 10:32:45] [INPUT]
a c e s s o   a o   s i s t e m a

[2026-04-10 10:33:02] [STATUS]
Login realizado com sucesso

[2026-04-10 10:34:10] [INPUT]
n a v e g a ç ã o   e m   p a i n e l   a d m i n i s t r a t i v o

[2026-04-10 10:35:27] [INFO] Fim da captura


## 🛡️ Reflexão sobre Defesa

### 🔐 Medidas de Proteção

#### 🦠 Antivírus
- Detecta e bloqueia arquivos maliciosos com base em assinaturas e comportamento
- Identifica atividades suspeitas, como criptografia em massa de arquivos
- Deve estar sempre atualizado para maior eficácia

#### 🔥 Firewall
- Monitora e controla o tráfego de rede (entrada e saída)
- Impede conexões não autorizadas, como envio de dados por keyloggers
- Pode bloquear comunicação com servidores maliciosos

#### 🧪 Sandboxing
- Executa arquivos suspeitos em ambiente isolado
- Permite analisar comportamentos sem comprometer o sistema principal
- Muito utilizado em análise de malware

#### 👤 Conscientização do Usuário
- Evitar clicar em links desconhecidos ou suspeitos
- Não baixar arquivos de fontes não confiáveis
- Verificar e-mails antes de abrir anexos
- Utilizar senhas fortes e autenticação em dois fatores

#### 🔄 Atualizações de Sistema
- Manter o sistema operacional e softwares atualizados
- Corrigir vulnerabilidades exploradas por malwares
- Reduzir riscos de ataques automatizados

#### 🔐 Backup de Dados
- Realizar backups frequentes
- Armazenar cópias em locais seguros (offline ou nuvem)
- Essencial para recuperação em casos de ransomware

## 📚 Aprendizados

Durante o desenvolvimento deste projeto, foi possível compreender:

- Como funciona a criptografia em ataques ransomware
- Técnicas básicas de captura de entrada do usuário
- Importância da segurança da informação
- Como pequenas vulnerabilidades podem ser exploradas

---

## 🚀 Conclusão

Este projeto reforça a importância da cibersegurança e demonstra, na prática, como ataques podem ser simulados para fins educacionais.

Além disso, evidencia a necessidade de boas práticas de segurança tanto por usuários quanto por empresas.

---

## ⚠️ Aviso Legal

Este projeto foi desenvolvido exclusivamente para fins educacionais.  
Não deve ser utilizado para atividades maliciosas.
