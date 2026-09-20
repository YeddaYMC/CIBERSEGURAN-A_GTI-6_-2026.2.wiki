# Resumo de Segurança da Informação e Cibersegurança

---

## Documento 1: Domínio de Cibersegurança
*(Arquivo: `1 - Domínio de Cibersegurança (10-08-26).pdf`)*

* **Era Pós-Internet:**
  * **O que é:** O cenário moderno de redes conectadas e compartilhamento massivo de recursos em padrões abertos.
  * **Como funciona:** Transfere dados valiosos por equipamentos de terceiros sem controle absoluto dos donos.
  * **Para que serve:** Explicar o aumento exponencial da superfície de ataques e vazamentos globais.

* **Phone Phreaking (ex.: Frequência 2600 Hz):**
  * **O que é:** A prática histórica de manipular o sistema telefônico por sinalização de áudio.
  * **Como funciona:** Emitia sons na mesma frequência das linhas (ex.: apito de brinquedo ou *blue boxes*) para burlar o sistema de cobrança.
  * **Para que serve:** Marcar o início histórico do movimento *hacker* e da exploração de falhas em telecomunicações.

* **Teoria dos Autômatos que se Autorreplicam:**
  * **O que é:** Um estudo teórico idealizado por John von Neumann (1940/1966).
  * **Como funciona:** Analisa a capacidade de um sistema mecânico/digital se copiar e infectar outros hospedeiros.
  * **Para que serve:** Servir de base científica para a criação e o entendimento do conceito de vírus de computador.

* **Creeper (1971) e Morris Worm (1988):**
  * **O que é:** Os primeiros códigos autorreplicáveis da história na ARPANET e na Internet.
  * **Como funciona:** O Creeper apenas exibia uma mensagem; o Morris Worm explorava estouro de *buffer* (*buffer overflow*) para se espalhar.
  * **Para que serve:** Mostrar a evolução dos programas autorreplicáveis de meros testes práticos para incidentes de impacto global.

* **Legislação Brasileira (PNSI - Decreto 12.572/2025 | PNCiber/CNCiber - Decreto 11.856/2023):**
  * **O que é:** O arcabouço legal que institui as Políticas Nacionais de Segurança da Informação e de Cibersegurança no Brasil.
  * **Como funciona:** Define diretrizes, protege infraestruturas críticas e estabelece o Comitê Nacional de Cibersegurança (CNCiber).
  * **Para que serve:** Orientar ações do Estado e da sociedade no combate a crimes cibernéticos e na promoção da resiliência nacional.

---

## Documento 2: Fundamentos – Tríade CIA
*(Arquivo: `2 - Fund. de Segurança da Informação - CIA (17-08-26).pdf`)*

* **Ativos de Informação:**
  * **O que é:** Tudo aquilo que possui valor para a organização (dados, hardware, software e pessoas).
  * **Como funciona:** É catalogado, avaliado e armazenado em meios físicos ou digitais.
  * **Para que serve:** Mapear com precisão o que necessita de proteção e controles de segurança.

* **Confidencialidade, Integridade e Disponibilidade (Tríade CIA):**
  * **Confidencialidade:**
    * **O que é:** Restrição de acesso aos dados.
    * **Para que serve:** Garantir que apenas entidades autorizadas vejam as informações.
  * **Integridade:**
    * **O que é:** Preservação da exatidão dos dados.
    * **Para que serve:** Garantir que a informação não seja alterada sem autorização.
  * **Disponibilidade:**
    * **O que é:** Acesso contínuo aos sistemas.
    * **Para que serve:** Garantir que o sistema esteja no ar sempre que o usuário legítimo precisar.

* **Autenticidade e Irretratabilidade (Não-Repúdio):**
  * **Autenticidade:**
    * **O que é:** Validação da origem da informação.
    * **Para que serve:** Confirmar que os dados vêm da real fonte declarada.
  * **Irretratabilidade:**
    * **O que é:** Impossibilidade de negação de autoria.
    * **Para que serve:** Garantir legalmente que o autor não possa negar a autoria de uma ação/mensagem.

* **Cubo de McCumber (O QUÊ + ONDE + COMO):**
  * **O que é:** Um modelo tridimensional de avaliação de segurança da informação.
  * **Como funciona:** Cruzamento direto de 3 eixos:
    1. **O QUÊ proteger?** $\rightarrow$ Princípios (Confidencialidade, Integridade e Disponibilidade).
    2. **ONDE está a informação?** $\rightarrow$ Estados (Transmissão, Armazenamento e Processamento).
    3. **COMO proteger?** $\rightarrow$ Contramedidas (Tecnologia, Políticas/Práticas e Pessoas).
  * **Para que serve:** Oferecer uma visão completa e estruturada da segurança em todos os estados do dado.

* **Hash (ex.: MD5):**
  * **O que é:** Um algoritmo matemático unidirecional.
  * **Como funciona:** Transforma qualquer volume de dados em um código alfanumérico de tamanho fixo.
  * **Para que serve:** Validar a integridade dos dados (se o hash mudar, o arquivo foi alterado).

---

## Documento 3: Fundamentos – Riscos, Ameaças e Vulnerabilidades
*(Arquivo: `3 - Fund. de Segurança da Informação - Riscos (24-08-26).pdf`)*

* **Risco (Consequência + Probabilidade):**
  * **O que é:** O efeito da incerteza nos objetivos da organização.
  * **Como funciona:** Mede o impacto/severidade de um evento combinado com a chance de ele ocorrer.
  * **Para que serve:** Prever desvios para evitar prejuízos ou aproveitar oportunidades de negócio.

* **Ameaça:**
  * **O que é:** A causa potencial de um incidente indesejado que causa danos aos ativos.
  * **Como funciona:** Pode ser de origem humana (interna/externa), natural (tempestades), física (incêndios) ou tecnológica (falha de hardware).
  * **Para que serve:** Mapear quais agentes ou eventos podem explorar as falhas da empresa.

* **Vulnerabilidade:**
  * **O que é:** Uma fragilidade, ponto fraco ou brecha em um ativo ou processo.
  * **Como funciona:** Permite que uma ameaça se concretize e gere um impacto negativo.
  * **Para que serve:** Indicar exatamente onde a segurança precisa ser reforçada ou corrigida.

* **Controle (Salvaguarda):**
  * **O que é:** Medida ou política aplicada para modificar o risco.
  * **Como funciona:** Atua reduzindo a probabilidade de falha ou mitigando o seu impacto (ex.: políticas de senha).
  * **Para que serve:** Reduzir os riscos a um nível aceitável para a organização.

* **Gestão de Riscos (ISO/IEC 27005):**
  * **Análise (Como é):** Determina o nível do risco cruzando **Severidade $\times$ Probabilidade**.
  * **Avaliação (O que fazer):** Compara o nível do risco com o apetite da empresa para classificá-lo em Aceitável, Tolerável ou Inaceitável.
  * **Para que serve:** Priorizar investimentos de segurança onde o risco é mais crítico.

* **Respostas ao Risco (Tratamento):**
  * **Mitigar:**
    * **Como:** Aplica controles.
    * **Para que serve:** Deixar o risco mais difícil de ocorrer ou menos impactante.
  * **Aceitar:**
    * **Como:** Reconhece o risco sem ação.
    * **Para que serve:** Economizar quando o custo do controle supera o prejuízo potencial.
  * **Transferir:**
    * **Como:** Contrata seguros ou terceiriza.
    * **Para que serve:** Repassar o prejuízo financeiro/operacional a terceiros.
  * **Evitar:**
    * **Como:** Elimina a atividade de risco.
    * **Para que serve:** Cancelar totalmente a chance de ocorrência do risco.

---

## Documento 4: Ameaças Cibernéticas (Parte I)
*(Arquivo: `4 - Ameaças Cibernéticas (parte I) (31-08-26).pdf`)*

* **Malware (Software Malicioso):**
  * **O que é:** Termo amplo para códigos ou programas criados para executar ações nocivas.
  * **Como funciona:** Infiltra-se via e-mails, links ou USB para roubar dados, espionar ou dominar o sistema.
  * **Para que serve (Tipos):**
    * *Vírus:* Requer ação do usuário para se copiar e espalhar.
    * *Worm:* Espalha-se sozinho de forma autônoma pela rede.
    * *Trojan:* Disfarça-se de programa útil para enganar o usuário.
    * *RAT:* Trojan que concede controle e acesso remoto total ao invasor.
    * *Ransomware:* Criptografa dados ou bloqueia o sistema cobrando um resgate.
    * *Rootkit:* Oculta a presença de malwares e concede acesso privilegiado.

* **Análise de Malware:**
  * **Análise Estática:**
    * **Como:** Examina o binário (strings, hashes, funções) sem executá-lo.
    * **Para que serve:** Extrair metadados e assinaturas rápidas.
  * **Análise Dinâmica:**
    * **Como:** Executa o malware em um ambiente isolado (*sandbox*).
    * **Para que serve:** Observar o comportamento em tempo real.
  * **Análise de Código:**
    * **Como:** Usa engenharia reversa (desmontagem/depuração).
    * **Para que serve:** Entender a lógica interna avançada do programa.
  * **Análise de Memória:**
    * **Como:** Examina a memória RAM.
    * **Para que serve:** Identificar técnicas evasivas e artefatos ocultos em execução.

* **Ataques de Falsificação (Spoofing):**
  * **ARP Spoofing:**
    * **Como:** Adulterar a tabela ARP.
    * **Para que serve:** Associar o IP do gateway ao MAC do atacante e interceptar pacotes locais.
  * **Man In The Middle (MITM):**
    * **Como:** Posição secreta entre a vítima e o servidor.
    * **Para que serve:** Ler, alterar e capturar dados que trafegam no canal.
  * **DNS Spoofing/Poisoning:**
    * **Como:** Injeção de registros falsos no cache DNS.
    * **Para que serve:** Redirecionar acessos a endereços legítimos para sites falsos/maliciosos.

---

## Documento 5: Ameaças Cibernéticas (Parte II)
*(Arquivo: `5 - Ameaças Cibernéticas (parte II) (14-09-26).pdf`)*

* **Ataques à Sessão:**
  * **Sequestro de Sessão (Session Hijacking):**
    * **Como:** Roubo do ID de sessão (*cookies*).
    * **Para que serve:** Assumir o perfil de um usuário já autenticado.
  * **XSS (Cross-Site Scripting):**
    * **Como:** Injeta scripts em sites vulneráveis.
    * **Para que serve:** Roubar *cookies* de sessão diretamente no navegador da vítima.
  * **Fixação de Sessão (Session Fixation):**
    * **Como:** Define previamente o ID de sessão.
    * **Para que serve:** Forçar a vítima a autenticar-se em um ID de conhecimento do atacante.
  * **QRLJacking:**
    * **Como:** Exibe um QR Code malicioso falso.
    * **Para que serve:** Enganar a vítima para que ela valide o acesso do atacante (ex.: WhatsApp Web, gov.br).

* **Negação de Serviço (DoS e DDoS):**
  * **DoS (Denial of Service):**
    * **O que é:** Ataque vindo de uma única fonte.
    * **Para que serve:** Esgotar recursos do alvo e tirar o serviço do ar.
  * **DDoS (Distributed DoS):**
    * **O que é:** Ataque vindo de múltiplas fontes (*Botnets*).
    * **Para que serve:** Tornar o bloqueio por firewall extremamente difícil devido ao grande volume de origens.
  * **Inundação (Flooding):**
    * **Como:** Envio massivo e contínuo de pacotes (Ping/ICMP, GET, SYN).
    * **Para que serve:** Esgotar a largura de banda e travar o servidor.
  * **Amplificação de DNS:**
    * **Como:** Envia requisições curtas com IP forjado da vítima para DNSs abertos.
    * **Para que serve:** Fazer os servidores responderem pacotes gigantescos contra o alvo, multiplicando o impacto.

* **Phishing e Engenharia Social:**
  * **Phishing:**
    * **O que é:** Fraude por e-mail, SMS ou telefone.
    * **Para que serve:** "Pescar" dados sensíveis usando iscas atrativas e engenharia social.
  * **Personificação:**
    * **Como:** Disfarçar-se de empresa ou pessoa confiável.
    * **Para que serve:** Ganhar a confiança da vítima para fazer solicitações indevidas.
  * **Spear Phishing:**
    * **Como:** Ataque altamente personalizado.
    * **Para que serve:** Atingir indivíduos ou setores específicos de uma organização.
  * **Whaling:**
    * **Como:** Spear Phishing focado.
    * **Para que serve:** Atingir executivos de alto escalão, diretores ou políticos.
  * **Pharming:**
    * **Como:** Redirecionamento por envenenamento de DNS.
    * **Para que serve:** Levar o usuário a uma cópia exata de um site bancário/serviço para roubar senhas.
  * **Clone Phishing:**
    * **Como:** Duplica um e-mail verdadeiro recebido.
    * **Para que serve:** Substituir apenas os links/anexos originais por opções maliciosas.