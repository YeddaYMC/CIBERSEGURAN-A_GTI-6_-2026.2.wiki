# Resumo de Segurança da Informação e Cibersegurança

---

## Documento 1: Domínio de Cibersegurança
*(Arquivo: `1 - Domínio de Cibersegurança (10-08-26).pdf`)*

* **Era Pós-Internet:**
  * **O que é:** O cenário moderno de redes conectadas e compartilhamento massivo de recursos em padrões abertos.
  * **Como funciona:** Transfere dados valiosos por equipamentos de terceiros sem controle absoluto dos donos.
  * **Para:** Explicar o aumento exponencial da superfície de ataques e vazamentos globais.

* **Phone Phreaking (ex.: Frequência 2600 Hz):**
  * **O que é:** A prática histórica de manipular o sistema telefônico por sinalização de áudio.
  * **Como funciona:** Emitia sons na mesma frequência das linhas (ex.: apito de brinquedo ou *blue boxes*) para burlar o sistema de cobrança.
  * **Para:** Marcar o início histórico do movimento *hacker* e da exploração de falhas em telecomunicações.

* **Teoria dos Autômatos que se Autorreplicam:**
  * **O que é:** Um estudo teórico idealizado por John von Neumann (1940/1966).
  * **Como funciona:** Analisa a capacidade de um sistema mecânico/digital se copiar e infectar outros hospedeiros.
  * **Para:** Servir de base científica para a criação e o entendimento do conceito de vírus de computador.

* **Creeper (1971) e Morris Worm (1988):**
  * **O que é:** Os primeiros códigos autorreplicáveis da história na ARPANET e na Internet.

ARPANET: Primeira rede de computadores em pacote (ancestral da internet).

Internet: Rede global que interconecta redes de computadores no mundo todo.

  * **Como funciona:** O Creeper apenas exibia uma mensagem; o Morris Worm explorava estouro de *buffer* (*buffer overflow*) para se espalhar.
  * **Para:** Mostrar a evolução dos programas autorreplicáveis de meros testes práticos para incidentes de impacto global.

* **Legislação Brasileira (PNSI - Decreto 12.572/2025 | PNCiber/CNCiber - Decreto 11.856/2023):**
  * **O que é:** O arcabouço legal que institui as Políticas Nacionais de Segurança da Informação e de Cibersegurança no Brasil.
  * **Como funciona:** Define diretrizes, protege infraestruturas críticas e estabelece o Comitê Nacional de Cibersegurança (CNCiber).
  * **Para :** Orientar ações do Estado e da sociedade no combate a crimes cibernéticos e na promoção da resiliência nacional.

---

## Documento 2: Fundamentos – Tríade CIA

C — Confidentiality (Confidencialidade)

I — Integrity (Integridade)

A — Availability (Disponibilidade)

*(Arquivo: `2 - Fund. de Segurança da Informação - CIA (17-08-26).pdf`)*

* **Ativos de Informação:**
  * **O que é:** Tudo aquilo que possui valor para a organização (dados, hardware, software e pessoas).
  * **Como funciona:** É catalogado, avaliado e armazenado em meios físicos ou digitais.
  * **Para:** Mapear com precisão o que necessita de proteção e controles de segurança.

* **Confidencialidade, Integridade e Disponibilidade (Tríade CIA):**
  * **Confidencialidade:**
    * **O que é:** Restrição de acesso aos dados.
    * **Para:** Garantir que apenas entidades autorizadas vejam as informações.
  * **Integridade:**
    * **O que é:** Preservação da exatidão dos dados.
    * **Para:** Garantir que a informação não seja alterada sem autorização.
  * **Disponibilidade:**
    * **O que é:** Acesso contínuo aos sistemas.
    * **Para:** Garantir que o sistema esteja no ar sempre que o usuário legítimo precisar.

* **Autenticidade e Irretratabilidade (Não-Repúdio):**
  * **Autenticidade:**
    * **O que é:** Validação da origem da informação.
    * **Para:** Confirmar que os dados vêm da real fonte declarada.
  * **Irretratabilidade:**
    * **O que é:** Impossibilidade de negação de autoria.
    * **Para:** Garantir legalmente que o autor não possa negar a autoria de uma ação/mensagem.

* **Cubo de McCumber (O QUÊ + ONDE + COMO):**
  * **O que é:** Um modelo tridimensional de avaliação de segurança da informação.
  * **Como funciona:** Cruzamento direto de 3 eixos:
    1. **O QUÊ proteger?** $\rightarrow$ Princípios (Confidencialidade, Integridade e Disponibilidade).
    2. **ONDE está a informação?** $\rightarrow$ Estados (Transmissão, Armazenamento e Processamento).
    3. **COMO proteger?** $\rightarrow$ Contramedidas (Tecnologia, Políticas/Práticas e Pessoas).
  * **Para:** Oferecer uma visão completa e estruturada da segurança em todos os estados do dado.
ESSE MODELO BUSCA GARANTIR QUE EM CADA ESTADO DA INFORMAÇÃO SE PROTEJA OS PRINCIPIOS CIA (Confidencialidade, Integridade e Disponibilidade) POR MEIO DE TECNOLOGIAS, POLITICAS E PESSOAS(treinamento).





```
               +-------------------------------------------------------+
              /                                                       /|
             /                  1- O QUE GARANTIR?                   / |
            /   Confidencialidade | Integridade | Disponibilidade   /  |
           /                         (CIA)                         /   |
          +-------------------------------------------------------+    |
          |                                                       | 3- |
          | 2- ESTADO (Onde está a informação?)                   | COMO
          |                                                       | PRO-
          |  • Transmissão (Envio)                                | TE-
          |  • Armazenamento (Recebido)                           | GER?
          |  • Processamento (Em uso)                             |    |
          |                                                       | Pro-
          |                                                       | tegen-
          |                                                       | do os
          |                                                       | ati-
          |                                                       | vos:
          |                                                       | •Tec-
          |                                                       |  nologia
          |                                                       | •Pessoas
          |                                                       | •Polí-
          |                                                       |  ticas
          |                                                       | (Miti-
          |                                                       |  gar)
          |                                                       | /
          +-------------------------------------------------------+/

```


* **Hash (ex.: MD5):**
  * **O que é:** Um algoritmo matemático unidirecional.
  * **Como funciona:** Transforma qualquer volume de dados em um código alfanumérico de tamanho fixo.
  * **Para:** Validar a integridade dos dados (se o hash mudar, o arquivo foi alterado).

---

## Documento 3: Fundamentos – Riscos, Ameaças e Vulnerabilidades
*(Arquivo: `3 - Fund. de Segurança da Informação - Riscos (24-08-26).pdf`)*

* **Risco (Consequência + Probabilidade):**
  * **O que é:** O efeito da incerteza nos objetivos da organização.
  * **Como funciona:** Mede o impacto/severidade de um evento combinado com a chance de ele ocorrer.
  * **Para :** Prever desvios para evitar prejuízos ou aproveitar oportunidades de negócio.

* **Ameaça:**
  * **O que é:** A causa potencial de um incidente indesejado que causa danos aos ativos.
  * **Como funciona:** Pode ser de origem humana (interna/externa), natural (tempestades), física (incêndios) ou tecnológica (falha de hardware).
  * **Para :** Mapear quais agentes ou eventos podem explorar as falhas da empresa.

* **Vulnerabilidade:**
  * **O que é:** Uma fragilidade, ponto fraco ou brecha em um ativo ou processo.
  * **Como funciona:** Permite que uma ameaça se concretize e gere um impacto negativo.
  * **Para :** Indicar exatamente onde a segurança precisa ser reforçada ou corrigida.

* **Controle (Salvaguarda):**
  * **O que é:** Medida ou política aplicada para modificar o risco.
  * **Como funciona:** Atua reduzindo a probabilidade de falha ou mitigando o seu impacto (ex.: políticas de senha).
  * **Para:** Reduzir os riscos a um nível aceitável para a organização.

* **Gestão de Riscos (ISO/IEC 27005):**
  * **Análise (Como é):** Determina o nível do risco cruzando **Severidade $\times$ Probabilidade**.
  * **Avaliação (O que fazer):** Compara o nível do risco com o apetite da empresa para classificá-lo em Aceitável, Tolerável ou Inaceitável.
  * **Para :** Priorizar investimentos de segurança onde o risco é mais crítico.

* **Respostas ao Risco (Tratamento):**
  * **Mitigar:**
    * **Como:** Aplica controles.
    * **Para :** Deixar o risco mais difícil de ocorrer ou menos impactante.
  * **Aceitar:**
    * **Como:** Reconhece o risco sem ação.
    * **Para :** Economizar quando o custo do controle supera o prejuízo potencial.
  * **Transferir:**
    * **Como:** Contrata seguros ou terceiriza.
    * **Para :** Repassar o prejuízo financeiro/operacional a terceiros.
  * **Evitar:**
    * **Como:** Elimina a atividade de risco.
    * **Para :** Cancelar totalmente a chance de ocorrência do risco.

---

## Documento 4: Ameaças Cibernéticas (Parte I)
*(Arquivo: `4 - Ameaças Cibernéticas (parte I) (31-08-26).pdf`)*

* **Malware (Software Malicioso):**
  * **O que é:** Termo amplo para códigos ou programas criados para executar ações nocivas.
  * **Como funciona:** Infiltra-se por e-mails, links ou pen drives para roubar dados, espionar ou controlar o sistema.
  * **Consequências:** Perda de dados, roubo de informações confidenciais e perda de controle do computador.
  * **Exemplo:** Baixar um arquivo infectado que trava o computador.
  * **Tipos de Malware:**
    * *Vírus:* Requer ação do usuário para se copiar e espalhar.
      * **Consequências:** Infecta outros arquivos e destrói dados.
      * **Exemplo:** Clicar em um arquivo .exe falso recebido por mensagem.
    * *Worm:* Espalha-se sozinho de forma autônoma pela rede.
      * **Consequências:** Lota e desacelera toda a rede de computadores.
      * **Exemplo:** Morris Worm que travou a internet em 1988.
    * *Trojan (Cavalo de Tróia):* Disfarça-se de programa útil para enganar o usuário.
      * **Consequências:** Abre portas secretas para roubo de dados sem o usuário notar.
      * **Exemplo:** Um jogo "grátis" que na verdade rouba senhas.
    * *RAT:* Trojan que concede controle e acesso remoto total ao invasor.
      * **Consequências:** O atacante mexe no seu computador à distância e pode ver a sua webcam.
      * **Exemplo:** Ver o cursor do mouse se movendo sozinho na tela.
    * *Ransomware:* Criptografa dados ou bloqueia o sistema cobrando um resgate.
      * **Consequências:** Perda permanente de arquivos se não pagar aos criminosos.
      * **Exemplo:** Todos os seus arquivos ficam bloqueados e aparece um aviso pedindo dinheiro.
    * *Rootkit:* Oculta a presença de malwares e concede acesso privilegiado.
      * **Consequências:** Torna quase impossível para o antivírus detectar a invasão.
      * **Exemplo:** Um programa invisível alterando as configurações do sistema.

* **Análise de Malware:**
  * **Análise Estática:**
    * **Como funciona:** Examina o arquivo (strings, hashes, funções) sem executá-lo.
    * **Para:** Extrair dados e assinaturas rápidas sem correr riscos.
    * **Consequências:** Pode não mostrar todas as ações escondidas do programa.
    * **Exemplo:** Ler o código de um programa em um editor de texto sem abri-lo.
  * **Análise Dinâmica:**
    * **Como funciona:** Executa o malware em um ambiente isolado (*sandbox*).
    * **Para:** Observar o comportamento e ações em tempo real.
    * **Consequências:** Se o isolamento falhar, pode infectar a rede real.
    * **Exemplo:** Abrir um programa suspeito em um computador de teste desligado da internet.
  * **Análise de Código:**
    * **Como funciona:** Usa engenharia reversa (desmontagem/depuração do código).
    * **Para:** Entender a lógica interna e o funcionamento avançado do programa.
    * **Consequências:** Exige muito tempo e conhecimento técnico profundo.
    * **Exemplo:** Desmontar o código binário no Ghidra.
  * **Análise de Memória:**
    * **Como funciona:** Examina a memória RAM do computador.
    * **Para:** Identificar programas espiões e artefatos ocultos em execução.
    * **Consequências:** Perdem-se os dados se o computador for desligado.
    * **Exemplo:** Procurar códigos maliciosos escondidos na RAM ativa do sistema.

* **Ataques de Falsificação (Spoofing):**
  * **ARP Spoofing:**
    * **Como funciona:** Adultera a tabela ARP da rede.
    * **Para:** Associar o IP do roteador ao endereço do atacante e desviar o tráfego.
    * **Consequências:** O atacante lê todas as suas mensagens e dados da rede.
    * **Exemplo:** O atacante se faz passar pelo roteador da sua rede Wi-Fi.
  * **Man In The Middle (MITM):**
    * **Como funciona:** O invasor se coloca secretamente entre a vítima e o servidor.
    * **Para:** Ler, alterar e capturar dados que passam na conversa.
    * **Consequências:** Roubo de senhas, conversas e dados bancários em tempo real.
    * **Exemplo:** Alguém interceptando dados em uma rede Wi-Fi pública e aberta.
  * **DNS Spoofing/Poisoning:**
    * **Como funciona:** Injeta dados falsos no servidor de nomes (DNS).
    * **Para:** Redirecionar acessos de sites verdadeiros para páginas falsas.
    * **Consequências:** A vítima digita o site certo mas entra no site do hacker e entrega a senha.
    * **Exemplo:** Digitar o site do banco e ser enviado para uma página falsa idêntica.

---

## Documento 5: Ameaças Cibernéticas (Parte II)
*(Arquivo: `5 - Ameaças Cibernéticas (parte II) (14-09-26).pdf`)*

* **Ataques à Sessão:**
  * **Sequestro de Sessão (Session Hijacking):**
    * **Como funciona:** Roubo do código de acesso (*cookie*) de uma conta já aberta.
    * **Para:** Entrar diretamente na conta da vítima sem precisar saber a senha.
    * **Consequências:** Perda total de controle das redes sociais ou e-mail.
    * **Exemplo:** O atacante copia o seu *cookie* e entra no seu Facebook.
  * **XSS (Cross-Site Scripting):**
    * **Como funciona:** Injeta códigos maliciosos em um site vulnerável.
    * **Para:** Roubar os *cookies* de sessão do navegador da vítima.
    * **Consequências:** Acesso não autorizado à conta enquanto você usa um site.
    * **Exemplo:** Clicar em um comentário em um fórum e ter os dados do navegador roubados.
  * **Fixação de Sessão (Session Fixation):**
    * **Como funciona:** O atacante cria e define com antecedência o código de sessão.
    * **Para:** Forçar a vítima a fazer login usando um código que o atacante já conhece.
    * **Consequências:** O atacante entra na sua conta logo após você fazer login.
    * **Exemplo:** Receber um link com `sessionid=123` e fazer login nessa página.
  * **QRLJacking:**
    * **Como funciona:** Exibe um QR Code falso em sites maliciosos.
    * **Para:** Enganar a vítima para ler o código e autorizar o login do atacante.
    * **Consequências:** Perda de acesso a contas como WhatsApp Web ou serviços governamentais.
    * **Exemplo:** Escanear um QR Code para "ganhar um prêmio" e dar acesso ao seu WhatsApp.

* **Negação de Serviço (DoS e DDoS):**
  * **DoS (Denial of Service):**
    * **O que é:** Ataque de sobrecarga vindo de **uma única fonte**.
    * **Para:** Esgotar recursos do alvo e tirar o serviço do ar.
    * **Consequências:** O site fica lento ou sai totalmente do ar.
    * **Exemplo:** Um computador enviando milhares de pedidos a um site até ele travar.
  * **DDoS (Distributed DoS):**
    * **O que é:** Ataque vindo de **múltiplas fontes em simultâneo** (*Botnets*).
    * **Para:** Tornar o bloqueio por firewall quase impossível.
    * **Consequências:** Paradas prolongadas e prejuízos gigantescos para empresas.
    * **Exemplo:** Milhares de computadores infectados acessando o mesmo site ao mesmo tempo.
  * **Inundação (Flooding):**
    * **Como funciona:** Envio massivo e contínuo de pacotes de dados (Ping, GET, SYN).
    * **Para:** Esgotar a internet e a memória do servidor alvo.
    * **Consequências:** Bloqueio total do tráfego normal da rede.
    * **Exemplo:** Enviar milhões de pings por segundo a um servidor.
  * **Amplificação de DNS:**
    * **Como funciona:** Envia pedidos curtos com o IP da vítima para servidores DNS abertos.
    * **Para:** Fazer os servidores responderem pacotes enormes contra a vítima.
    * **Consequências:** Derruba conexões fortes com um esforço muito pequeno do atacante.
    * **Exemplo:** Enviar uma pergunta de 30 bytes e o servidor responder 1500 bytes para a vítima.

* **Phishing e Engenharia Social:**
  * **Phishing:**
    * **O que é:** Fraude usando mensagens falsas (e-mail, SMS, chamadas).
    * **Para:** "Pescar" senhas, dados bancários e cartões de crédito.
    * **Consequências:** Perda financeira e roubo de identidade.
    * **Exemplo:** Receber um SMS dizendo que a sua encomenda está retida e pedindo seus dados.
  * **Personificação:**
    * **Como funciona:** Disfarçar-se de empresa ou pessoa conhecida.
    * **Para:** Ganhar a confiança da vítima para pedir dados ou transferências.
    * **Consequências:** Entrega voluntária de dados secretos por engano.
    * **Exemplo:** Um e-mail fingindo ser do seu banco pedindo para atualizar a senha.
  * **Spear Phishing:**
    * **Como funciona:** Ataque personalizado com dados reais da vítima.
    * **Para:** Atingir pessoas ou setores específicos de uma empresa.
    * **Consequências:** Alto risco de sucesso na invasão de empresas.
    * **Exemplo:** E-mail com o seu nome e o nome do seu chefe pedindo um documento.
  * **Whaling:**
    * **Como funciona:** Spear Phishing focado exclusivamente em cargos altos.
    * **Para:** Enganar diretores, executivos (CEOs) ou políticos.
    * **Consequências:** Grandes fraudes financeiras e vazamento de segredos da empresa.
    * **Exemplo:** E-mail falso pedindo ao diretor financeiro para fazer uma transferência urgente.
  * **Pharming:**
    * **Como funciona:** Redirecionamento através do envenenamento do DNS.
    * **Para:** Levar o usuário para um site falso sem ele perceber nada de estranho.
    * **Consequências:** Roubo silencioso de credenciais bancárias.
    * **Exemplo:** Entrar no site do seu banco e ser enviado para uma cópia perfeita do hacker.
  * **Clone Phishing:**
    * **Como funciona:** Cópia exata de um e-mail verdadeiro que a vítima já recebeu.
    * **Para:** Trocar os links e anexos originais por versões com vírus.
    * **Consequências:** A vítima confia na mensagem e clica no link infectado.
    * **Exemplo:** Reenvio de uma fatura real recebida no mês passado, mas com o link de pagamento alterado.