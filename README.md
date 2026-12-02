# TutoriaAI

**Aprendizagem, autonomia e próximos passos acadêmicos.**

[![Acessar o TutoriaAI](https://img.shields.io/badge/site-TutoriaAI-2563EB)](https://tutoriaai.netlify.app)

O **TutoriaAI** é um projeto brasileiro de tecnologia educacional que busca ajudar estudantes a aprender de verdade, identificar lacunas de conhecimento, estudar com orientação e acompanhar a própria evolução. A proposta é ir além de uma IA que entrega respostas prontas: o sistema deve apoiar a compreensão, a prática, a revisão, a autonomia e a preparação para o Ensino Médio, ENEM, vestibulares e outros objetivos acadêmicos.

> **Sobre esta documentação:** este README consolida decisões, instruções, dificuldades e avanços registrados nas conversas e nos arquivos de continuidade do projeto até **02/12/2026**. Não é uma transcrição literal de todas as mensagens. Quando o histórico não confirma que algo foi publicado ou testado na versão online, isso é indicado como pendente ou não verificado.

---

## Índice

1. [Visão e objetivos](#1-visão-e-objetivos)
2. [Princípios que orientam o produto](#2-princípios-que-orientam-o-produto)
3. [Histórico de desenvolvimento](#3-histórico-de-desenvolvimento)
4. [Como o sistema funciona](#4-como-o-sistema-funciona)
5. [Tutor externo: Mago dos Vestibulares LLM](#5-tutor-externo-mago-dos-vestibulares-llm)
6. [Relatórios JSON e acompanhamento](#6-relatórios-json-e-acompanhamento)
7. [Sala de Aula e Mago dos Professores](#7-sala-de-aula-e-mago-dos-professores)
8. [Arquitetura e tecnologias](#8-arquitetura-e-tecnologias)
9. [Armazenamento e retrocompatibilidade](#9-armazenamento-e-retrocompatibilidade)
10. [Dificuldades encontradas e aprendizados](#10-dificuldades-encontradas-e-aprendizados)
11. [Decisões de identidade visual e experiência](#11-decisões-de-identidade-visual-e-experiência)
12. [Privacidade, segurança e uso responsável](#12-privacidade-segurança-e-uso-responsável)
13. [Instruções permanentes para continuar o desenvolvimento](#13-instruções-permanentes-para-continuar-o-desenvolvimento)
14. [Como publicar e atualizar](#14-como-publicar-e-atualizar)
15. [Roadmap](#15-roadmap)
16. [Checklist de testes](#16-checklist-de-testes)
17. [Estado conhecido e pontos a confirmar](#17-estado-conhecido-e-pontos-a-confirmar)

---

## 1. Visão e objetivos

### 1.1 Problema que originou o projeto

O projeto começou a partir da observação de que muitos estudantes usam ferramentas de IA principalmente para obter respostas prontas, copiar resoluções ou terminar atividades rapidamente. Isso pode ajudar a concluir uma tarefa, mas não garante que o estudante tenha compreendido o conteúdo.

A proposta do TutoriaAI é transformar a IA em uma ferramenta de aprendizagem orientada. Em vez de substituir o raciocínio do estudante, ela deve ajudar a desenvolver esse raciocínio.

### 1.2 Objetivo principal

Criar um ambiente de estudos que permita ao estudante:

- escolher o que precisa aprender;
- definir um objetivo e o tempo realmente disponível;
- receber uma sessão de estudo organizada;
- utilizar um tutor de IA com orientações pedagógicas;
- praticar e revisar o conteúdo;
- registrar dificuldades e resultados;
- acompanhar seu progresso por assunto, competência e habilidade;
- preparar-se para provas escolares, ENEM, FUVEST, ITA, UNICAMP, UNESP e outros processos seletivos.

### 1.3 Visão de longo prazo

A visão é fazer o TutoriaAI acompanhar a jornada acadêmica de uma pessoa desde o Ensino Médio até seus próximos passos educacionais e profissionais. Isso inclui fortalecer conhecimentos, ajudar professores a compreender dificuldades coletivas e individuais, orientar a preparação para processos seletivos e, futuramente, aproximar estudantes de professores universitários, profissionais e oportunidades acadêmicas.

### 1.4 Público inicial

Estudantes do Ensino Médio e candidatos ao ENEM e vestibulares. A primeira exploração pedagógica foi concentrada em Matemática, especialmente em habilidades relevantes para o ENEM, mas o produto evoluiu para permitir sessões sobre diferentes disciplinas.

---

## 2. Princípios que orientam o produto

Estas regras devem orientar tanto a interface quanto os tutores de IA e qualquer mudança no código.

1. **Aprendizagem antes de respostas prontas:** explicar, praticar, corrigir e desenvolver autonomia.
2. **Adaptação ao estudante real:** considerar objetivo, conhecimento prévio, tempo, rotina, preferências e feedback.
3. **Começar deve ser simples:** evitar questionários longos e planejamento obrigatório antes de iniciar o estudo.
4. **Flexibilidade sem culpa:** uma mudança de rotina não deve gerar automaticamente uma pilha de tarefas atrasadas.
5. **Transparência:** apresentar como disponível apenas aquilo que realmente está implementado e funcionando.
6. **Preservação:** evoluir sem remover telas, funções, links, fontes ou dados existentes sem autorização.
7. **Privacidade:** coletar o mínimo necessário e evitar dados sensíveis, especialmente quando houver estudantes menores de idade.
8. **Evidência antes de conclusão:** um erro isolado não confirma uma lacuna permanente; relatórios devem distinguir fatos observados de hipóteses.
9. **Custo controlado:** priorizar ferramentas gratuitas ou de baixo custo e não pressupor treinamento de um modelo próprio.
10. **Experiência acessível:** a versão para celular deve oferecer os mesmos recursos essenciais da versão desktop.

---

## 3. Histórico de desenvolvimento

O projeto passou por diferentes formatos. Esta linha do tempo registra a evolução técnica e as mudanças de direção mais relevantes.

### Etapa 1 — Primeiros protótipos com planilhas e formulários

**Período registrado: outubro de 2026.**

A primeira arquitetura prática utilizou Google Sheets, Google Forms e Google Apps Script.

- **Versão 1.1:** protótipo inicial de Matemática, com questões, respostas e geração de relatórios.
- **Versão 1.3:** piloto de automação adaptativa, com planilha como fonte principal dos dados, formulários para responder atividades e scripts para selecionar questões e gerar relatórios.
- **Versão 2.0:** ampliação para o Ensino Médio.
- **Versão 2.1:** inclusão de questões contextualizadas no estilo ENEM.

A documentação da versão 1.3 definiu uma separação entre questões aprovadas e questões em rascunho. Questões novas deveriam ser revisadas antes de entrar no banco utilizado pelos estudantes.

**Aprendizados dessa etapa:**

- a planilha poderia funcionar como uma primeira base de dados;
- os formulários permitiam coletar respostas sem construir uma aplicação completa;
- a IA deveria receber apenas os dados necessários para aquela atividade;
- memória de conversas não deveria ser confundida com armazenamento permanente;
- limites de planos gratuitos, permissões do Apps Script e autorização de acesso precisavam ser considerados;
- a seleção inicial de questões ainda era baseada em filtros e ordem de identificadores, não em um algoritmo completo de adaptação ao histórico.

### Etapa 2 — Tutoria orientada por prompts e banco de questões

A ideia evoluiu de uma planilha automatizada para um sistema que coordenasse questões, explicações, pistas e acompanhamento.

Os princípios pedagógicos definidos nessa fase incluíram:

- fazer uma pergunta por vez;
- oferecer pistas graduais em vez de revelar imediatamente a solução;
- verificar cálculos e raciocínios;
- revisar pré-requisitos quando necessário;
- aumentar a dificuldade somente quando houver evidências de compreensão;
- propor novas questões para verificar se houve aprendizagem;
- produzir relatórios objetivos, sem afirmar domínio com base em poucas respostas;
- diferenciar observações confirmadas de hipóteses sobre a dificuldade do aluno.

### Etapa 3 — Experimentos com geração de código por IA

Foi realizada uma tentativa de desenvolvimento com Claude Code. O resultado incluiu arquivos React/TSX parciais, como `HomeScreen.tsx`, `SessionScreen.tsx` e `props.ts`, mas não formava, por si só, uma aplicação React completa com todas as dependências e configurações necessárias.

**Decisão aprendida:** esses arquivos não deveriam substituir o site funcional sem uma integração completa e validação. A fonte de verdade deveria continuar sendo o projeto que efetivamente pudesse ser executado e publicado.

### Etapa 4 — Primeira aplicação web estática

O projeto passou a utilizar uma aplicação web concentrada principalmente em `index.html`, com HTML, CSS e JavaScript. O site foi publicado na Netlify e passou a oferecer uma experiência mais acessível do que os protótipos de planilha.

As primeiras funções incluíram:

- formulário de personalização da sessão;
- plano de estudo em etapas;
- instruções copiáveis para um tutor externo;
- links para materiais e fontes;
- histórico de sessões no navegador;
- exportação de dados em JSON.

Nessa fase, o site era um organizador de estudo e uma ponte para um tutor externo. Não era correto descrevê-lo como uma IA autônoma integrada por API: a conversa ocorria no serviço externo, e a passagem de informações dependia de copiar e colar.

### Etapa 5 — Versões 6.3 e 6.3.1

**Versão 6.3 documentada em 23/11/2026.**

A versão 6.3 incorporou melhorias de navegação, sessão, histórico, importação de relatórios e visualização do progresso. Entre os avanços descritos estavam:

- navegação e etapas mais claras;
- barra de navegação inferior para celular;
- melhorias de acessibilidade e atalhos;
- sugestões rápidas de assuntos;
- avisos e feedback de validação;
- preferências de estudo salvas localmente;
- rascunho temporário da sessão;
- checklist das etapas e retorno ao site após abrir o tutor;
- repetição ou exclusão individual de sessões;
- importação e exportação do histórico;
- gráficos empilhados de resultados por competência e habilidade;
- leitura de relatórios JSON a partir de arquivo;
- filtros, ordenação e possibilidade de retomar um assunto com dificuldade.

Também foram registrados cuidados de compatibilidade:

- preservar `tutoriaai_demo_v1` e `tutoriaai_assessments_v1`;
- preservar o formato JSON v1 do tutor;
- manter o prompt externo dentro do limite de caracteres estabelecido para o fluxo;
- manter links oficiais de editais e acervos;
- manter validação de JSON e consistência das contagens;
- evitar dependências externas desnecessárias de JavaScript e CSS.

Uma decisão de conteúdo foi não adicionar automaticamente NotebookLM e Khan Academy como fontes da Biblioteca. O acesso ao Mago dos Vestibulares deveria permanecer em um botão separado. Um link na Biblioteca não significa que o conteúdo foi automaticamente carregado no NotebookLM.

**Versão 6.3.1:** evolução da identidade visual e da experiência, incluindo a paleta de cores descrita na seção de design.

### Etapa 6 — Sala de Aula 6.3.2 e tentativa de compartilhamento

A documentação da versão 6.3.2 descreveu uma nova área de Sala de Aula com:

- área do professor para criar turmas;
- código de entrada;
- consulta de matrículas e relatórios;
- área do estudante para entrar em uma turma e enviar um relatório JSON;
- campo para o link do Mago dos Professores LLM;
- demonstração local;
- integração opcional planejada com Supabase Auth, PostgreSQL e Row Level Security (RLS).

O principal problema identificado foi o armazenamento local. Sem um projeto Supabase configurado, os dados ficavam no `localStorage` do navegador. Assim, professor e estudante só conseguiam simular o fluxo no mesmo navegador/aparelho. Isso explica a mensagem observada durante os testes no celular informando que a demonstração dependia do mesmo navegador.

A documentação da versão 6.3.2 incluía instruções de configuração do Supabase e de habilitação administrativa do papel de professor. Porém, **não há confirmação suficiente de que o projeto Supabase real tenha sido configurado, testado e publicado na conta do projeto**. A presença de instruções ou código opcional não significa que a sincronização estivesse ativa.

### Etapa 7 — Versão 6.5.0: simplificação da Sala de Aula

O contexto técnico datado de **01/12/2026** descreve a versão 6.5.0 como um site estático em HTML, CSS e JavaScript, publicado na Netlify, sem backend próprio ativo para a Sala de Aula.

A versão documentada apresenta:

- página inicial;
- área Aprender/Preparar;
- planejamento e sessão;
- Biblioteca;
- Meu progresso;
- Sala de Aula com organização local de turmas e importação de JSON;
- gráficos e exportação de relatórios;
- alternância entre tema claro e escuro;
- Termos de Uso e Aviso de Privacidade no primeiro acesso.

Nessa arquitetura, o professor pode receber os relatórios por um canal externo e importá-los manualmente no site. O aluno não precisa entrar em uma sala pelo TutoriaAI para que o professor analise o arquivo JSON. Essa simplificação evita depender de uma sincronização que ainda não esteja configurada.

**Atenção à versão publicada:** a versão 6.5.0 é a última fotografia técnica integral descrita nos documentos de continuidade consultados. Ela não prova, por si só, que o mesmo arquivo esteja atualmente implantado no Netlify.

### Etapa 8 — Auditoria da base v63

Em **28/11/2026**, foi definida a versão-base identificada na conversa como **v63**, com a auditoria como primeira prioridade. Essa identificação deve ser mantida como referência de trabalho, mas não deve ser confundida automaticamente com os números de release 6.3.2 ou 6.5.0.

A regra para essa fase é auditar primeiro o que já existe, confirmar o comportamento real e corrigir problemas sem iniciar uma reformulação que comprometa as funções atuais.

### Situação de publicação

- **Endereço publicado informado pelo responsável:** <https://tutoriaai.netlify.app>
- **Base de auditoria escolhida:** v63, conforme conversa de 28/11/2026.
- **Última fotografia técnica integral documentada:** `index_6.5.0.html`, descrita no contexto mestre de 01/12/2026.
- **Regra:** antes de qualquer alteração, conferir o `index.html` mais recente que está no repositório e comparar com a versão publicada.

---

## 4. Como o sistema funciona

### 4.1 Fluxo do estudante

1. O estudante informa o assunto que deseja aprender.
2. Define o objetivo, por exemplo compreender um assunto, preparar-se para uma prova, revisar ou resolver uma dificuldade.
3. Escolhe o tempo disponível. As opções documentadas incluem sessões curtas de 5, 10, 15 e 25 minutos, além de durações maiores em algumas versões.
4. Pode informar disposição atual, conhecimento prévio, exame/fase e como prefere receber apoio.
5. Pode incluir um link ou trecho de material. O sistema inclui essas informações nas instruções, mas **não lê automaticamente o conteúdo do link**.
6. O TutoriaAI organiza uma sessão com etapas de início, aprendizagem e verificação.
7. O site gera instruções personalizadas para o tutor externo.
8. O estudante copia as instruções e abre o Mago dos Vestibulares LLM.
9. O estudante realiza a conversa de estudo no serviço externo.
10. Ao retornar, registra como foi a sessão no TutoriaAI.
11. Ao encerrar a conversa externa, solicita ao tutor um relatório JSON e importa esse arquivo em Meu progresso.
12. Consulta indicadores, gráficos e histórico, podendo exportar os dados.

### 4.2 Áreas da aplicação

| Área | Finalidade | Situação na última documentação integral |
|---|---|---|
| Visão geral / Página inicial | Apresentar a proposta e os caminhos de uso | Implementada |
| Aprender / Preparar | Definir assunto, objetivo, tempo e preferências | Implementada |
| Plano e sessão | Organizar etapas e gerar instruções para o tutor | Implementada |
| Biblioteca | Reunir referências, editais e links | Implementada |
| Meu progresso | Registrar sessões, importar relatórios e mostrar indicadores | Implementada |
| Sala de Aula | Organizar turmas localmente e importar relatórios de alunos | Implementada na arquitetura local descrita |
| Modo claro/escuro | Alternar a apresentação e guardar preferência | Implementada |
| Termos e privacidade | Apresentar informações legais e registrar aceite local | Implementada, com revisão legal ainda necessária |

A lista descreve o snapshot técnico documentado, não uma garantia de que cada função esteja sem erros na versão de produção.

---

## 5. Tutor externo: Mago dos Vestibulares LLM

### 5.1 Função

O **Mago dos Vestibulares LLM** é o tutor externo usado no fluxo do TutoriaAI. Ele foi concebido como professor de Ensino Médio, mentor socrático e tutor adaptativo, com foco em aprendizagem e preparação para ENEM, FUVEST, ITA, UNICAMP, UNESP e outros exames.

O site prepara um prompt com o contexto do estudante e o envia ao serviço externo por meio de copiar/colar. O caderno NotebookLM não é uma API do site e não deve ser descrito como uma integração automática.

### 5.2 Regras pedagógicas principais

- ensinar em vez de somente entregar respostas;
- compreender a intenção mesmo quando a mensagem tiver abreviações ou erros de digitação;
- fazer uma pergunta por vez quando isso ajudar a aprendizagem;
- usar pistas graduais;
- permitir que o estudante peça explicação, resumo, exemplos, exercícios ou conversa livre;
- ajustar o nível conforme o desempenho demonstrado;
- não presumir conhecimento que não foi demonstrado;
- explicar erros e retomar pré-requisitos;
- encerrar com próximos passos objetivos;
- produzir o relatório no formato JSON acordado quando solicitado.

### 5.3 Fontes e prevenção de informações inventadas

A orientação do tutor é utilizar somente fontes efetivamente disponibilizadas e autorizadas no caderno. Para regras, programas, provas, datas e gabaritos, deve-se priorizar documentos oficiais vigentes.

Não deve:

- inventar questões oficiais;
- inventar códigos BNCC/INEP;
- inventar citações, páginas ou referências;
- afirmar que abriu um link ou consultou um documento que não estava acessível;
- tratar um exercício autoral como se fosse uma questão oficial;
- alegar atualização automática de fontes.

As fontes oficiais e os editais de cada processo seletivo devem ser conferidos em suas páginas institucionais. O link de um material colocado no formulário do site é enviado como contexto, mas o TutoriaAI não garante que o tutor externo consiga abrir esse conteúdo.

### 5.4 NotebookLM e limites de prompt

O NotebookLM foi usado como ambiente para organizar cadernos e instruções. Durante o desenvolvimento, foi necessário reduzir e condensar prompts para respeitar limites de caracteres do serviço. Houve uma exigência prática de manter o prompt dentro de aproximadamente 10.000 caracteres, com revisão adicional quando uma versão ficou acima desse limite.

Também foi observado limite de uso do plano gratuito informado pelo usuário. Esses limites pertencem ao serviço externo e podem mudar; não são controlados pelo TutoriaAI.

### 5.5 Mago dos Professores LLM

Foi planejado um segundo caderno, o **Mago dos Professores LLM**, para receber relatórios de uma turma e ajudar o docente a identificar dificuldades recorrentes, preparar aulas e sugerir atividades gerais ou específicas.

Na arquitetura documentada, o TutoriaAI exporta os JSON e permite guardar/abrir o link do caderno. A análise ocorre no serviço externo; não existe atualização automática do NotebookLM pelo site.

---

## 6. Relatórios JSON e acompanhamento

### 6.1 Contrato de dados

O formato de referência do relatório é a versão 1 (`versao: 1`). Exemplo simplificado:

```json
{
  "versao": 1,
  "aluno": "Nome ou identificador curto",
  "tema": "Assunto estudado",
  "questoes": {
    "total": 10,
    "sem_ajuda": 4,
    "com_pistas": 3,
    "erros": 3
  },
  "competencias": [],
  "habilidades": [],
  "fortes": [],
  "revisar": [],
  "proximo_passo": "Revisar o assunto."
}
```

### 6.2 Regras de validação

- `total` deve ser igual à soma de `sem_ajuda`, `com_pistas` e `erros`.
- Competências e habilidades devem usar apenas mapeamentos verificáveis.
- Cada item de competência/habilidade utiliza os campos `codigo`, `nome`, `total`, `sem_ajuda` e `com_pistas`.
- Listas sem informação comprovada podem ficar vazias.
- Relatórios antigos sem o campo `aluno` podem exigir identificação manual na área docente.

### 6.3 O que os relatórios comprovam — e o que não comprovam

O site valida a estrutura e a consistência das contagens. Ele não verifica independentemente se:

- a IA corrigiu corretamente as respostas;
- a análise pedagógica do tutor está correta;
- o aluno identificado no JSON é realmente quem enviou o relatório;
- o relatório veio de uma fonte confiável;
- o estudante domina permanentemente uma habilidade.

Os gráficos refletem os dados recebidos. Um relatório sem dados suficientes não deve ser usado para fazer conclusões fortes.

### 6.4 Exportação e importação

O fluxo documentado permite importar um JSON colado ou selecionado como arquivo, analisar os dados na interface e exportar relatórios individuais ou conjuntos. A importação é manual e deve ser validada com arquivos de teste antes de uso real.

---

## 7. Sala de Aula e Mago dos Professores

### 7.1 Evolução da ideia

A Sala de Aula passou por duas abordagens documentadas:

1. **Modelo 6.3.2:** proposta de entrada de alunos por código, envio de relatórios e opção de conexão ao Supabase para compartilhar dados entre contas/dispositivos.
2. **Modelo 6.5.0:** simplificação para funcionamento local. O professor cria/organiza turmas e importa manualmente os JSON recebidos por canais externos, sem depender de uma sincronização ainda não configurada.

### 7.2 Fluxo local do professor

1. Criar uma turma no site.
2. Opcionalmente cadastrar estudantes manualmente.
3. Receber o JSON dos estudantes por e-mail, WhatsApp ou outro canal externo.
4. Colar o conteúdo ou selecionar o arquivo `.json`.
5. Confirmar a identificação do aluno; se o JSON não tiver essa informação, preencher manualmente.
6. Consultar a turma ou filtrar um estudante.
7. Visualizar resultados individuais e coletivos, assuntos, competências, habilidades e evolução por relatório.
8. Exportar um relatório individual ou o conjunto da turma.
9. Abrir o Mago dos Professores LLM para utilizar os relatórios como fonte.

### 7.3 Limitações do modo local

- Os dados ficam no navegador/perfil e domínio em que foram criados.
- Não há sincronização automática entre aparelhos ou navegadores.
- O professor precisa receber e importar os arquivos manualmente.
- O TutoriaAI não envia relatórios automaticamente para o NotebookLM.
- O campo `aluno` é uma identificação declarada no JSON, não uma autenticação.
- Os gráficos refletem o conteúdo dos relatórios importados.

### 7.4 Supabase: histórico e situação

A documentação 6.3.2 descreveu integração opcional com Supabase Auth, PostgreSQL e RLS. Para ativá-la seriam necessários projeto, execução do SQL de configuração, URL do projeto, chave pública e configuração segura de permissões para docentes.

A documentação posterior da versão 6.5.0 descreve a Sala de Aula como local e sem backend ativo. Portanto:

- não presumir que o Supabase esteja conectado;
- não presumir que o papel de professor esteja configurado em produção;
- não presumir que o fluxo de códigos funcione entre aparelhos;
- só alterar essa situação depois de verificar o código atual e testar com contas fictícias em dispositivos/perfis separados.

---

## 8. Arquitetura e tecnologias

### 8.1 Arquitetura principal documentada

| Camada | Tecnologia / ferramenta | Uso |
|---|---|---|
| Interface | HTML | Estrutura do site |
| Estilo | CSS | Layout, identidade visual e responsividade |
| Lógica | JavaScript | Navegação, formulários, planos, armazenamento, importação e exportação |
| Hospedagem | Netlify | Publicação do site estático |
| Repositório | GitHub | Histórico e edição dos arquivos |
| Tutor externo | NotebookLM | Caderno do Mago dos Vestibulares LLM |
| Relatórios | JSON | Troca de resultados entre tutor, estudante, site e professor |
| Protótipos iniciais | Google Sheets, Forms e Apps Script | Banco inicial de questões, atividades e relatórios |
| Backend opcional histórico | Supabase | Proposta experimental de autenticação e compartilhamento, não confirmada como ativa |

### 8.2 Arquivo principal

A versão estática documentada concentra grande parte da aplicação no `index.html`. Por isso, pequenas alterações podem afetar várias áreas do produto. Antes de modificar o arquivo, é obrigatório localizar os elementos HTML, funções JavaScript, chaves de armazenamento e contratos de dados relacionados à mudança.

### 8.3 Integração experimental com API Gemini

Foi preparado anteriormente um pacote experimental de Netlify Functions para chamar a API Gemini por uma rota de servidor. O teste registrado retornou HTTP 502 no endpoint do site e status 400 na resposta upstream do Gemini. A função ocultava parte da mensagem detalhada do Google, impedindo identificar a causa exata.

Não há confirmação de que essa integração experimental tenha sido corrigida e colocada em produção. A arquitetura documentada posteriormente voltou a descrever o fluxo com tutor externo por cópia/colagem, sem chamadas automáticas à API Gemini.

**Regra:** não anunciar integração nativa com Gemini até existir teste ponta a ponta confirmado na versão publicada.

---

## 9. Armazenamento e retrocompatibilidade

Na fotografia técnica da versão 6.5.0 foram registradas as seguintes chaves:

| Chave | Finalidade |
|---|---|
| `tutoriaai_demo_v1` | Histórico principal de sessões |
| `tutoriaai_profile_v1` | Preferências/perfil básico de estudo |
| `tutoriaai_draft_v1` (`sessionStorage`) | Rascunho temporário da sessão |
| `tutoriaai_assessments_v1` | Relatórios importados em Meu progresso |
| `tutoriaai_classroom_demo_v1` | Turmas, membros e relatórios da área docente local |
| `tutoriaai_theme_v1` | Preferência de tema claro/escuro |
| `tutoriaai_terms_acceptance_v1` | Registro local do aceite dos termos |

### Regras obrigatórias

- Não renomear nem apagar chaves existentes sem necessidade demonstrada.
- Não substituir silenciosamente dados já gravados.
- Não mudar o contrato JSON v1 sem uma estratégia de compatibilidade.
- Antes de migração, exportar/duplicar os dados e testar com cópias.
- Manter compatibilidade com relatórios antigos sempre que possível.
- Registrar qualquer mudança de estrutura e a forma de migração.

`localStorage` normalmente persiste depois de fechar o navegador, mas não é uma base central. Os dados podem ser apagados ao limpar os dados do site, mudar de perfil de navegador ou trocar de domínio/origem. `sessionStorage` é temporário e fica associado à sessão/aba.

**Importante para Netlify:** publicar em outro domínio ou origem não transfere automaticamente o histórico local. Para preservar dados, usar o mesmo domínio e exportar os arquivos antes das atualizações.

---

## 10. Dificuldades encontradas e aprendizados

Esta seção registra problemas que apareceram no processo. Alguns foram resolvidos por decisões de arquitetura; outros precisam continuar no checklist de validação.

### 10.1 Protótipos e automações iniciais

**Dificuldade:** scripts e formulários dependiam de permissões do Google e de acionadores específicos. A convivência de scripts antigos e novos poderia direcionar respostas para abas diferentes.

**Aprendizado/decisão:** testar em uma cópia da planilha, autorizar scripts com atenção e separar os destinos/acionadores das versões. A documentação 1.3 explica que o novo formulário gravava em `RESPOSTAS_13`, evitando interpretar uma atividade nova como o formulário de diagnóstico antigo.

### 10.2 Código gerado por IA incompleto

**Dificuldade:** a tentativa com Claude Code entregou componentes TSX parciais, mas não um projeto completo pronto para publicar.

**Aprendizado/decisão:** não substituir o site funcional por arquivos soltos. Verificar dependências, estrutura e execução antes de integrar código externo.

### 10.3 Integração Gemini com erro HTTP

**Dificuldade:** a função da Netlify retornou HTTP 502, enquanto a chamada ao Gemini retornou status 400. A função ocultava a mensagem upstream detalhada.

**Aprendizado/decisão:** status genérico não identifica a causa. É necessário preservar diagnóstico seguro no servidor, sem expor API keys ou informações sensíveis. A correção completa e o teste ponta a ponta não foram confirmados.

### 10.4 Limite de caracteres do NotebookLM

**Dificuldade:** prompts extensos ultrapassavam o limite prático informado para o caderno. Uma versão chegou a ficar acima de 10.000 caracteres.

**Aprendizado/decisão:** reduzir repetições, consolidar regras e priorizar instruções essenciais. O prompt precisa continuar completo o suficiente para preservar segurança pedagógica, fontes, fluxo de conversa e formato de relatório.

### 10.5 Formatação ao copiar código

**Dificuldade:** ao copiar respostas de geração de código para outro local, apareceram linhas/separadores extras (três barras/linhas separadoras), atrapalhando a colagem.

**Instrução definida:** quando gerar arquivos para publicação, entregar o conteúdo no formato de arquivo completo e limpo, sem inserir separadores decorativos ou blocos extras dentro do conteúdo que será copiado. Separar instruções explicativas do código e deixar claro onde começa e termina o arquivo.

### 10.6 Professor e aluno em navegadores diferentes

**Dificuldade:** o teste da Sala de Aula local mostrou que os dados criados em um navegador não apareciam automaticamente em outro aparelho. No celular surgiu a mensagem de que professor e estudante precisavam usar o mesmo navegador na demonstração.

**Causa:** `localStorage` é local à origem e ao perfil do navegador. Sem backend compartilhado, não existe sincronização real.

**Decisão:** não apresentar o modo local como uma sala de aula online multiusuário. A versão posterior documentada simplificou o recebimento pelo professor via importação manual de JSON. Sincronização entre dispositivos exige backend e autenticação efetivamente configurados.

### 10.7 Preservação do histórico após publicação

**Dificuldade:** alterar domínio/origem ou limpar os dados do navegador pode fazer o histórico parecer perdido.

**Aprendizado/decisão:** manter o mesmo domínio Netlify e exportar histórico e relatórios antes de atualizar. A troca de domínio exige exportação/importação manual.

### 10.8 Responsividade e elementos móveis

**Dificuldade registrada:** a barra inferior do site no celular chegou a disputar espaço com o rodapé/identificação da Netlify.

**Instrução:** verificar a parte inferior da tela em diferentes alturas e larguras, incluindo botões fixos, rodapé, avisos e área segura do aparelho. A correção final desse conflito precisa ser reconfirmada no arquivo e no site publicado.

### 10.9 Fontes e acesso automático a materiais

**Dificuldade:** a presença de links na Biblioteca podia ser interpretada como se os documentos já estivessem disponíveis no caderno NotebookLM.

**Decisão:** explicar que o site lista referências, mas não adiciona arquivos automaticamente ao NotebookLM. Não alegar que um link foi lido ou que uma fonte foi atualizada sem confirmação.

### 10.10 Separação entre recurso atual e expansão futura

**Dificuldade:** descrições da página inicial podiam misturar funcionalidades implementadas com funcionalidades planejadas.

**Decisão:** separar claramente o que está disponível hoje do roadmap. A interface deve parecer profissional e coerente, mas nunca prometer recursos que ainda não funcionam.

---

## 11. Decisões de identidade visual e experiência

### 11.1 Paleta solicitada

A identidade visual definida para a evolução do site deve utilizar:

- azul-claro;
- azul;
- roxo;
- verde-limão;
- preto;
- branco;
- laranja.

A versão 6.3.1 registrou como alvo visual aproximado: branco 55%, azul-claro 22%, azul 10%, preto 6%, roxo 3%, verde-limão 2% e laranja 2%. Essas proporções são uma referência de direção visual, não uma regra rígida para todos os componentes.

### 11.2 Logotipo

A direção aprovada foi um símbolo minimalista, bidimensional, com uma seta reinterpretada como um **T estilizado**, acompanhado do nome **Tutoria AI**. A marca também deve funcionar como botão para retornar à página inicial.

### 11.3 Interface

Preferências registradas:

- visual moderno, claro, interativo e profissional;
- mais riqueza de cores sem perder legibilidade;
- modo claro e modo escuro;
- mesma qualidade funcional em desktop e celular;
- navegação e botões intuitivos;
- textos claros e sem promessas exageradas;
- logo clicável para voltar à página inicial;
- rodapé com Termos de Uso, privacidade e referência à LGPD;
- apresentação dos termos/aviso no primeiro acesso, com registro local do aceite.

### 11.4 Comunicação do produto

A preferência do responsável é que o site tenha aparência de produto final e confiável. Evitar chamar o produto de “protótipo”, “demonstração” ou “em desenvolvimento” no conteúdo principal, exceto quando o texto estiver explicando uma expansão futura ou limitação real que precise ser informada.

Essa preferência precisa coexistir com avisos legais e técnicos honestos. Não esconder limitações reais para tornar o produto visualmente mais convincente.

### 11.5 Apresentação do projeto

Foi preparado material visual para apresentação à banca, incluindo uma folha A4 com dois modelos de apresentação e QR Code. Também foi trabalhado um pitch curto em estilo Shark Tank, com foco em:

- problemas de aprendizagem observados;
- gratuidade/acessibilidade;
- uso de IA como apoio ao estudo;
- acompanhamento de resultados;
- possibilidade de apoiar professores;
- eficiência e responsabilidade no uso de recursos.

Esses materiais fazem parte da história de apresentação do projeto, não de funcionalidades técnicas do site.

---

## 12. Privacidade, segurança e uso responsável

O TutoriaAI pode ser utilizado por estudantes menores de idade. Portanto, privacidade e segurança devem ser requisitos de arquitetura desde o começo.

### 12.1 Regras técnicas

- Não colocar API keys secretas, senhas, `service_role`, tokens privados ou credenciais administrativas no HTML, JavaScript do navegador, GitHub ou frontend da Netlify.
- `localStorage` não é criptografia nem controle de acesso.
- Não tratar o nome no JSON como prova de identidade.
- Validar formato, contagens e conteúdo importado antes de exibir ou exportar.
- Tratar entradas de texto e HTML com segurança para reduzir risco de XSS.
- Validar URLs antes de abrir links externos.
- Não enfraquecer políticas RLS em eventual backend.
- Testar permissões com contas fictícias antes de qualquer uso real.
- Planejar exportação, exclusão, backup, retenção e resposta a incidentes.

### 12.2 Regras de uso

- Utilizar dados fictícios nos testes.
- Evitar inserir informações de saúde, psicológicas, documentos, endereço ou outros dados sensíveis nos relatórios.
- Não usar dados reais de estudantes antes da revisão adequada de privacidade, permissões, avisos, autorizações e regras da instituição responsável.
- Verificar a identidade e o vínculo de professores antes de conceder permissões docentes em uma futura versão com autenticação.
- Considerar o melhor interesse de crianças e adolescentes em qualquer nova funcionalidade social ou de compartilhamento.

### 12.3 Avisos legais

Termos e avisos de privacidade presentes na interface são uma etapa de transparência, mas não representam por si só uma auditoria jurídica nem garantem conformidade com a LGPD. O texto, os fluxos de consentimento e a operação real devem ser revisados antes de uma utilização institucional ou comercial com estudantes.

---

## 13. Instruções permanentes para continuar o desenvolvimento

As instruções abaixo consolidam as orientações dadas durante o desenvolvimento e devem ser seguidas por qualquer pessoa ou IA que altere o projeto.

### 13.1 Antes de editar

1. Usar o arquivo `index.html` mais recente do repositório como fonte de verdade da implementação.
2. Não confiar apenas em capturas de tela, versões antigas, resumos ou arquivos de ZIP anteriores.
3. Inspecionar a estrutura atual, as funções JavaScript, IDs HTML, estilos, chaves `localStorage` e formatos JSON envolvidos.
4. Identificar o que já funciona antes de propor uma nova implementação.
5. Fazer uma cópia de segurança do arquivo e exportar os dados locais antes de mudanças que possam afetar armazenamento.
6. Separar claramente recursos implementados, problemas conhecidos e ideias futuras.

### 13.2 Durante a edição

1. **Não criar uma nova versão nem modificar arquivos sem pedido explícito.**
2. Preservar todas as funções existentes; não remover telas, links, fontes ou comportamentos sem autorização.
3. Preferir alterações pequenas e verificáveis.
4. Não reescrever toda a aplicação quando uma correção pontual for suficiente.
5. Preservar as chaves locais e o JSON v1, salvo quando uma migração for necessária e documentada.
6. Não adicionar bibliotecas externas ou serviços pagos sem necessidade clara e avaliação de custo.
7. Não colocar segredos no frontend.
8. Não afirmar que uma função está concluída sem teste.
9. Manter textos em português do Brasil e explicar limitações reais.
10. Ao entregar código, explicar exatamente qual arquivo substituir e fornecer o conteúdo integral quando a substituição completa for mais segura que a edição de trechos.

### 13.3 Como orientar o responsável pelo projeto

O responsável está aprendendo programação e prefere instruções práticas, curtas e graduais. Ao explicar uma tarefa:

- indicar o nome exato do arquivo;
- indicar onde localizar o arquivo no VS Code ou GitHub;
- dizer exatamente o que substituir ou adicionar;
- evitar instruções vagas como “ajuste a função” sem mostrar o local;
- explicar como salvar e validar;
- avançar em etapas pequenas;
- não repetir uma etapa que já foi confirmada como concluída;
- evitar longos ciclos de diagnóstico quando já há evidência suficiente para propor uma solução objetiva.

### 13.4 Testes obrigatórios depois de mudanças

Verificar, conforme a mudança:

- sintaxe do HTML, CSS e JavaScript;
- navegação entre todas as áreas;
- geração e cópia das instruções do tutor;
- importação de JSON válido e tratamento de JSON inválido;
- coerência das contagens do relatório;
- gravação e leitura de dados locais;
- exportação e reimportação;
- preservação do histórico existente;
- gráficos e filtros;
- fluxo da Sala de Aula;
- funcionamento dos links externos;
- desktop e celular;
- tema claro e escuro;
- rodapé, botões fixos, avisos e áreas seguras de tela;
- retrocompatibilidade com dados de versões anteriores.

### 13.5 Prompt de contexto para uma IA que continuará o projeto

O texto a seguir pode ser usado como instrução inicial ao fornecer este README e o `index.html` atual a outra IA:

> Considere este README como o histórico consolidado e o contexto do TutoriaAI. Leia também o `index.html` mais recente que vou fornecer; ele é a fonte de verdade sobre a implementação atual. Primeiro, identifique a missão, as funcionalidades existentes, as dificuldades conhecidas e a próxima prioridade. Não gere nem altere código antes de eu solicitar. Separe recursos implementados de planos futuros. Ao editar, preserve todas as funções, links, fontes, chaves de armazenamento e o contrato JSON existente. Trabalhe em mudanças pequenas, explique exatamente onde alterar e como testar. Não invente resultados de testes nem afirme que integrações estão funcionando sem confirmação.

---

## 14. Como publicar e atualizar

### 14.1 Publicação estática na Netlify

O processo documentado para as versões estáticas é:

1. Confirmar que o arquivo `index.html` correto está na raiz do pacote/repositório preparado para publicação.
2. Fazer backup do arquivo atual.
3. Exportar o histórico e os relatórios do site antes de atualizar.
4. Publicar a nova versão na Netlify pelo método conectado ao GitHub ou pelo deploy manual utilizado no projeto.
5. Manter o mesmo domínio/origem quando for importante preservar os dados locais já gravados.
6. Abrir o site publicado e testar as áreas principais em desktop e celular.
7. Confirmar que os dados antigos continuam acessíveis.

### 14.2 Atenção ao domínio

Os dados em `localStorage` são vinculados à origem do site. Uma publicação em outro domínio não transfere os dados automaticamente. Se houver troca de domínio, exportar os arquivos no site antigo e importar no novo quando essa opção estiver disponível.

### 14.3 Repositório GitHub

O repositório deve manter o histórico das mudanças e permitir identificar qual versão foi publicada. Antes de substituir arquivos:

- conferir o nome e a data do arquivo;
- evitar manter cópias antigas com nomes confusos como se fossem a versão atual;
- registrar mudanças importantes no histórico de commits;
- não enviar chaves, tokens ou credenciais;
- manter um backup externo das versões funcionais.

---

## 15. Roadmap

As próximas etapas abaixo são propostas e decisões de direção. Não devem ser apresentadas como funcionalidades já concluídas.

### Prioridade 1 — Auditoria e estabilização

- confirmar a versão-base v63 e a versão efetivamente publicada;
- auditar navegação, formulários, sessão, Biblioteca, Meu progresso e Sala de Aula;
- validar importação/exportação JSON;
- corrigir falhas sem retirar recursos;
- revisar responsividade e conflitos no rodapé móvel;
- testar retrocompatibilidade e armazenamento local.

### Prioridade 2 — Motor de Adaptação da Jornada de Aprendizagem

A visão estratégica é adaptar o planejamento à rotina real do estudante, não obrigá-lo a cumprir um cronograma rígido.

O motor deverá considerar quatro dimensões:

1. **Perfil e objetivos:** matérias, metas, vestibulares, conhecimentos prévios e preferências.
2. **Rotina e disponibilidade:** compromissos, dias ocupados, horários livres e margem para imprevistos.
3. **Contexto do dia:** tempo disponível, disposição autorrelatada e dificuldade para começar.
4. **Evolução:** relatórios, duração real, desempenho e feedback.

### Modelo de planejamento escolhido: híbrido e adaptativo

- sugerir horários sem obrigar o estudante a segui-los;
- manter atividades flexíveis e priorizadas;
- reservar espaço para pausas e imprevistos;
- fazer check-ins curtos;
- oferecer uma atividade pequena quando houver pouco tempo;
- dividir tarefas quando for difícil começar;
- reorganizar prioridades quando um dia for perdido, sem transferir tudo automaticamente;
- permitir aceitar, editar ou pedir nova organização;
- explicar por que determinada atividade foi recomendada.

Ciclo proposto:

`Perfil → Planejamento → Check-in → Sessão → Feedback/Relatório → Atualização do perfil → Replanejamento`

O perfil deve ser construído progressivamente. Informações variáveis do dia não devem ser transformadas automaticamente em características permanentes.

### Prioridade 3 — Três prompts coordenados para Gemini

1. **Arquiteto do perfil:** coleta informações progressivamente e organiza objetivos, preferências, rotina e conhecimentos em um JSON de perfil.
2. **Planejador híbrido:** utiliza perfil, prioridades e check-in para criar planos semanais e diários flexíveis.
3. **Tutor de execução e evolução:** conduz a sessão, explica, propõe exercícios, adapta dificuldade, recolhe feedback e gera relatórios.

No início, a transferência pode ocorrer por copiar/colar JSON. Uma integração automática por API é uma etapa técnica separada e exige implementação e testes próprios.

### Prioridade 4 — Google Agenda

Integração futura proposta por OAuth 2.0 e Google Calendar API. A primeira etapa deve ser somente leitura, com autorização explícita e escopo mínimo. Criar ou alterar eventos seria posterior e sempre dependeria de autorização do usuário. Tokens não podem ficar no HTML.

### Prioridade 5 — Comunidade Acadêmica TutoriaAI

Visão futura de uma rede de professores universitários e profissionais verificados, com conteúdos, orientação acadêmica/profissional, informações sobre cursos, universidades, eventos e oportunidades.

Como estudantes menores de idade podem usar a plataforma, a primeira versão dessa comunidade deve priorizar conteúdo público, moderação e regras claras. Não implementar mensagens privadas irrestritas sem verificação e medidas adequadas de proteção.

---

## 16. Checklist de testes

Use esta lista antes de considerar uma atualização estável.

### Fluxo de estudo

- [ ] Preencher assunto, objetivo e tempo.
- [ ] Testar campos avançados e preferências opcionais.
- [ ] Gerar o plano e conferir as etapas.
- [ ] Copiar as instruções e abrir o tutor externo.
- [ ] Voltar ao site e registrar o resultado da sessão.
- [ ] Confirmar que a sessão aparece no histórico.

### Relatórios e progresso

- [ ] Importar JSON válido.
- [ ] Importar JSON com contagens inconsistentes e conferir a mensagem de erro.
- [ ] Importar JSON antigo compatível.
- [ ] Conferir indicadores e gráficos.
- [ ] Exportar e reimportar os dados.
- [ ] Confirmar que uma atualização não apagou dados anteriores.

### Sala de Aula

- [ ] Criar turma local.
- [ ] Importar relatório de aluno.
- [ ] Conferir identificação individual e resultados coletivos.
- [ ] Exportar relatório individual e da turma.
- [ ] Verificar que a interface não promete sincronização quando estiver em modo local.

### Interface e publicação

- [ ] Testar desktop e celular.
- [ ] Testar tema claro e escuro.
- [ ] Conferir menu, rodapé e botões fixos em telas pequenas.
- [ ] Conferir links externos e botão do Mago.
- [ ] Conferir aceite dos Termos e Aviso de Privacidade.
- [ ] Testar o domínio publicado, não apenas a prévia local.

---

## 17. Estado conhecido e pontos a confirmar

| Item | Registro consolidado | Próxima verificação |
|---|---|---|
| Site | URL informada: `https://tutoriaai.netlify.app` | Confirmar o conteúdo atualmente publicado |
| Base de trabalho | v63 escolhida para auditoria em 28/11/2026 | Comparar com o repositório e o deploy |
| Snapshot integral | `index_6.5.0.html` documentado em 01/12/2026 | Confirmar se é posterior/igual ao código de produção |
| Tutor externo | Mago dos Vestibulares LLM via NotebookLM | Conferir link e permissões atuais no código |
| Integração API Gemini | Houve experimento com erro 502/400 | Não considerar funcional até teste ponta a ponta |
| Sala de Aula | Modo local descrito na documentação 6.5.0 | Validar no site publicado e confirmar escopo |
| Supabase | Integração opcional descrita na documentação 6.3.2 | Não assumir configuração ativa |
| JSON | Contrato v1 documentado | Testar com relatórios reais anonimizados/fictícios |
| Armazenamento | Chaves locais listadas na seção 9 | Confirmar no `index.html` mais recente antes de migrar |
| Mobile | Conflito de rodapé/barra inferior foi relatado | Reproduzir e confirmar correção |
| Segurança/LGPD | Avisos e cuidados documentados | Revisão técnica e jurídica antes de uso real em escala |

---

## Encerramento

O TutoriaAI evoluiu de um piloto com planilhas e formulários para uma aplicação web que organiza sessões de estudo, prepara instruções para um tutor externo, registra progresso e permite analisar relatórios. O desenvolvimento foi marcado por decisões importantes: priorizar aprendizagem real, preservar compatibilidade, evitar integrações não confirmadas, manter o custo baixo e construir o produto em etapas verificáveis.

A prioridade de continuidade é estabilizar e auditar a base atual antes de expandir. A evolução de longo prazo é transformar o TutoriaAI em um sistema adaptativo que ajude o estudante a aprender e construir uma rotina possível a partir das condições que tem hoje.
