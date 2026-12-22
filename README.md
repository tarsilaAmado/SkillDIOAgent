# Estudo Teórico Integrado: Especialização de Agentes, Segurança Ofensiva, Malwares e Governança em Nuvem

---

## 1. Especialização de Agentes por Arquivos (Perspectiva Teórica)

Em vez de depender de treinamento de modelo, a especialização de um agente pode ser modelada por artefatos textuais declarativos que definem postura, escopo e critérios de julgamento:

- **Roteiro da habilidade (`SKILL.md`):** estabelece regras de conduta (cautela antes de prescrever, separação entre fatos, hipóteses e lacunas) e um formato estável de saída.
- **Documentação humana (`README.md`):** explicita a finalidade, os limites e os casos de uso esperados da especialização.
- **Base conceitual (`security-basics.md`):** fixa o vocabulário comum (vulnerabilidade, ameaça, risco, tríade CID e princípios preventivos).
- **Persona e roteamento (`persona.md` e `AGENTS.md`):** alinham o tom analítico e determinam quando a análise de risco deve ser acionada.

> **Modelo conceitual de triagem:** todo achado é avaliado por contexto, lacunas de informação, **impacto**, **probabilidade**, **severidade** e critério de verificação posterior, apoiado em táticas amplas como *Initial Access* e *Execution*.

---

## 2. Ataques Baseados em Credenciais e Limites de Auditoria

- **Dinâmicas de acesso:** força bruta clássica, dicionário, *password spraying* e *credential stuffing* diferem no volume por conta, na dependência de vazamentos externos e no padrão temporal de detecção[cite: 1].
- **Leitura crítica de ferramentas:** limitações de sessão, bloqueios e ruído impedem tratar ausência de achado como prova de segurança[cite: 1].
- **Mitigação estrutural:** MFA resistente a *phishing*, eliminação de credenciais padrão, rotação e correlação de logs.

---

## 3. Fundamentos de Pentest, Enumeração e Pós-Exploração

- **Visibilidade:** *black box*, *gray box* e *white box* equilibram realismo externo e profundidade interna.
- **Separação de escopo:** enumeração descreve o alvo (usuários, aplicações, rotas), enquanto a origem pertence ao avaliador; a pós-exploração mede impacto interno após o acesso inicial.

---

## 4. Anatomia Conceitual de Malwares e Resiliência

- **Ransomware:** envolve seleção de alvos, cifragem e ruptura de disponibilidade; a recuperação sustentável depende de *backups* isolados/imutáveis e testes periódicos, não de suposições sobre chaves[cite: 2, 3].
- **Keylogger:** combina captura de entrada, redução de visibilidade e canais de saída; a defesa foca em *hooks* comportamentais, menor privilégio e controle de *egress*[cite: 2, 3].
- **Fator humano:** engenharia social e dependências comprometidas continuam sendo vetores centrais[cite: 2, 3].

---

## 5. Governança, Proteção e Telemetria na AWS

| Eixo | Conceitos-Chave | Função na Defesa |
| :--- | :--- | :--- |
| **Identidade e segredos** | IAM Groups, IAM Roles, IAM Identity Center, Secrets Manager | Reduzir credenciais estáticas e centralizar governança |
| **Criptografia e borda** | TLS/ACM, KMS, CloudHSM, WAF, Shield | Proteger dados em trânsito/repouso e filtrar abusos de rede/aplicação |
| **Postura e detecção** | Inspector, GuardDuty, Security Hub | Avaliar vulnerabilidades, anomalias e conformidade multi-conta |
| **Auditoria e resposta** | CloudTrail, Config, Artifact, CloudWatch | Rastrear chamadas de API, histórico de configuração e contenção reversível |

---

## 6. Síntese para Investigação e Contenção

A maturidade operacional exige tratar alertas como hipóteses, explicitar o que ainda não foi confirmado e priorizar medidas reversíveis com avaliação clara de impacto no negócio antes de ações disruptivas.
