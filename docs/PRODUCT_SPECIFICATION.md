# Bookkeeper — Visão do produto e especificação funcional

## 1. Visão do produto

O Bookkeeper é um assistente pessoal de leitura. Seu objetivo é ajudar cada pessoa a organizar sua biblioteca, acompanhar o que está lendo, registrar ideias e reflexões, descobrir novos livros e conversar naturalmente sobre suas leituras.

A experiência deve ser simples, acolhedora e pessoal. O usuário não deve precisar aprender uma lista de comandos para conseguir interagir com o Bookkeeper.

O produto deve funcionar como um companheiro de leitura: organizado quando necessário, conversacional por padrão.

## 2. Princípios fundamentais

- **Conversa natural:** o usuário pode escrever mensagens comuns, sem precisar iniciar uma conversa por meio de um comando específico.
- **Biblioteca pessoal:** cada usuário possui seus próprios livros, registros, metas e histórico.
- **Privacidade:** dados de um usuário nunca podem ser exibidos a outro.
- **Confiabilidade:** informações externas devem ter fontes identificáveis e não devem ser inventadas.
- **Segurança:** nunca solicitar senha, cookies ou credenciais da Amazon.
- **Controle do usuário:** alterações importantes devem ser confirmadas quando houver risco de erro ou ambiguidade.
- **Proteção contra spoilers:** respostas sobre livros devem respeitar o progresso de leitura informado pelo usuário.
- **Evolução gradual:** cada funcionalidade deve ser implementada e testada antes de ser considerada concluída.

## 3. Funcionalidades do produto

### 3.1. Entrada e orientação

**1. `/start` — Apresentação e início**

- Apresentar o Bookkeeper.
- Explicar brevemente o que ele pode fazer.
- Identificar o usuário e preparar sua experiência.
- Permitir começar uma biblioteca do zero ou importar livros.
- Não exigir configurações desnecessárias para começar.

**2. `/help` — Ajuda**

- Explicar as funcionalidades disponíveis.
- Mostrar exemplos de solicitações em linguagem natural.
- Apresentar comandos específicos quando forem úteis.
- Informar limitações de funcionalidades ainda não implementadas.

### 3.2. Biblioteca

**3. `/biblioteca` — Minha biblioteca**

- Exibir os livros cadastrados.
- Organizar por status de leitura.
- Permitir navegação paginada.
- Mostrar informações principais de cada livro.
- Evitar exposição de bibliotecas de outros usuários.

**4. `/buscar` — Buscar livros**

- Pesquisar na biblioteca pessoal.
- Permitir busca por título, autor e outros dados disponíveis.
- Apresentar resultados relevantes.
- Diferenciar livros já cadastrados de resultados externos.

**5. `/adicionar` — Adicionar livro**

- Permitir cadastro manual.
- Solicitar informações necessárias, como título e autor.
- Aceitar informações complementares, como editora, edição, ISBN e formato.
- Consultar serviços bibliográficos quando apropriado.
- Confirmar os dados antes de cadastrar quando houver incerteza.
- Verificar duplicatas.

**6. `/detalhes` — Detalhes do livro**

- Exibir informações bibliográficas.
- Mostrar status de leitura e progresso.
- Apresentar registros e reflexões relacionados.
- Mostrar histórico de alterações relevantes.
- Evitar spoilers além do progresso informado.

**7. `/lendo` — Livros em andamento**

- Listar livros atualmente em leitura.
- Mostrar página ou percentual, quando disponíveis.
- Permitir atualizar o progresso.
- Permitir acompanhar mais de uma leitura simultânea.

**8. `/quero_ler` — Lista de desejos**

- Organizar livros que o usuário deseja ler.
- Permitir adicionar, consultar e remover títulos.
- Permitir mover um livro para leitura.
- Preservar a lista individual de cada usuário.

**9. `/lidos` — Livros concluídos**

- Listar livros finalizados.
- Registrar datas de início e conclusão quando disponíveis.
- Permitir consultar avaliações e reflexões associadas.
- Preservar o histórico de leitura.

### 3.3. Progresso e acompanhamento

**10. `/progresso` — Atualização da leitura**

- Registrar página atual.
- Registrar percentual de conclusão.
- Atualizar o progresso de um livro específico.
- Aceitar atualizações em linguagem natural, como "li mais 20 páginas".
- Validar informações para evitar progresso incoerente.

**11. `/finalizar` — Concluir livro**

- Marcar um livro como concluído.
- Registrar a data de conclusão.
- Atualizar o histórico e as estatísticas.
- Oferecer a possibilidade de registrar uma avaliação ou reflexão.

**12. `/historico` — Histórico de leitura**

- Consultar livros iniciados e concluídos.
- Exibir datas e mudanças de status.
- Preservar registros anteriores.
- Permitir visualizar a trajetória de leitura.

**13. `/metas` — Metas de leitura**

- Criar metas pessoais.
- Permitir metas por período ou quantidade de livros.
- Acompanhar evolução.
- Informar quando uma meta for atingida.
- Permitir alterar metas.

**14. `/estatisticas` — Estatísticas**

- Quantidade de livros lidos.
- Livros em andamento e na lista de desejos.
- Evolução por período.
- Páginas lidas, quando houver dados.
- Progresso em relação às metas.
- Apresentação clara e baseada somente nos dados registrados.

### 3.4. Diário e memória de leitura

**15. `/diario` — Diário de leitura**

- Registrar pensamentos e acontecimentos relacionados à leitura.
- Associar registros a livros.
- Permitir referência a capítulos ou páginas.
- Consultar, editar e excluir registros.
- Preservar a privacidade dos registros.

**16. `/reflexoes` — Reflexões**

- Consultar reflexões registradas.
- Organizar por livro e período.
- Recuperar ideias anteriores.
- Permitir que a IA utilize esses registros como contexto, respeitando a privacidade e o contexto do usuário.

### 3.5. Conversa natural e inteligência artificial

**17. Conversa natural — experiência permanente**

A conversa não deve depender de um comando `/conversar`.

O usuário deve poder escrever diretamente ao Bookkeeper, como escreveria para uma pessoa. A conversa é uma capacidade central e permanente do produto.

Exemplos:

- "Estou lendo um livro novo."
- "O que você acha desse personagem?"
- "Qual foi o último livro que terminei?"
- "Quero atualizar minha leitura para a página 120."
- "Me indica algo parecido com o que li mês passado."
- "Anota essa ideia no meu diário."

O Bookkeeper deve:

- Identificar a intenção da mensagem.
- Utilizar o contexto da biblioteca e do histórico.
- Distinguir perguntas de solicitações que alteram dados.
- Pedir esclarecimento quando não souber a qual livro o usuário se refere.
- Confirmar ações quando necessário.
- Manter continuidade contextual sem obrigar o usuário a repetir informações.
- Não executar alterações importantes com base em interpretações incertas.

**Inteligência artificial e contexto**

A IA deve ser capaz de:

- Responder perguntas sobre livros.
- Conversar sobre personagens, temas e histórias.
- Considerar o progresso de leitura.
- Utilizar informações da biblioteca e do diário.
- Recomendar livros com justificativas.
- Evitar spoilers.
- Diferenciar fatos conhecidos de interpretações e opiniões.
- Informar quando não tiver dados suficientes.

### 3.6. Áudio

**18. `/audio` — Interação por voz**

- Receber mensagens de voz.
- Transcrever o conteúdo.
- Permitir ditar registros para o diário.
- Interpretar solicitações faladas.
- Responder inicialmente em texto.
- Possibilitar respostas em áudio futuramente.

### 3.7. Identificação, catálogo e descoberta de livros

**19. `/isbn` — Consulta por ISBN e catálogo**

- Consultar livros pelo ISBN.
- Buscar informações bibliográficas em fontes confiáveis.
- Identificar título, autor, editora, edição e formato quando disponíveis.
- Permitir confirmação dos dados antes do cadastro.
- Diferenciar edições e formatos.
- Tratar a identificação por ISBN e o enriquecimento bibliográfico como funcionalidades essenciais do lançamento.

**20. `/ofertas` — Ofertas e promoções**

- Consultar ofertas somente quando o usuário solicitar; não executar buscas automáticas nem enviar alertas espontâneos.
- Priorizar Amazon Brasil no lançamento e permitir outras fontes confiáveis quando disponíveis.
- Apresentar título, autor, gênero quando conhecido, formato, preço atual, preço anterior quando verificável, link direto e data/hora da consulta.
- Informar validade da promoção quando a fonte disponibilizar essa informação.
- Não apresentar promoção expirada como atual.
- Permitir pesquisa geral ou filtrada por gênero, autor e interesses do usuário.

**21. `/gratuitos` — Livros gratuitos do dia**

- Consultar livros gratuitos somente quando o usuário solicitar.
- Oferecer uma lista geral dos livros gratuitos encontrados no dia da consulta.
- Personalizar e ordenar os resultados usando os gêneros, autores e interesses identificáveis na biblioteca pessoal do usuário.
- Permitir buscas por gênero específico, autor ou interesse, além da lista personalizada.
- Priorizar Amazon Brasil no lançamento e fontes legais e confiáveis.
- Diferenciar gratuidade efetiva de promoção temporária; indicar claramente quando a gratuidade for promocional.
- Confirmar a disponibilidade no momento da consulta e registrar data/hora, fonte e link direto.
- Apresentar título, autor, gênero quando conhecido, formato e preço/condição de acesso.
- Nunca classificar como gratuito um livro cujo preço ou disponibilidade não tenha sido verificado.
- Organizar os resultados por gênero e, quando útil, destacar a correspondência com os interesses da biblioteca.

**22. `/precos` — Consulta de preços**

- Consultar preços somente quando o usuário solicitar.
- Consultar um livro específico ou pesquisar por gênero, autor e interesses.
- Comparar formatos e lojas quando houver dados suficientes.
- Apresentar valores, fonte, formato, links diretos e data/hora da consulta.
- Não inventar preços, descontos ou disponibilidade.

**Listas de descoberta e compartilhamento — requisito essencial**

- As listas de livros gratuitos e ofertas devem poder ser compartilhadas, inclusive com pessoas que não utilizam o Bookkeeper.
- Disponibilizar compartilhamento pelo Telegram e pelo WhatsApp, respeitando os recursos e limites de cada plataforma.
- A lista compartilhada deve ser legível e conter, para cada livro, título, autor, gênero quando conhecido, preço/condição, formato quando conhecido e link direto.
- Incluir a data/hora da consulta e deixar claro que preço e disponibilidade podem mudar.
- Permitir compartilhar a lista completa ou resultados filtrados por gênero.
- Não exigir que o destinatário tenha conta no Bookkeeper para abrir os links dos livros.

## 4. Integrações previstas

O produto poderá utilizar:

- **Telegram:** interface inicial de interação e canal de compartilhamento de listas.
- **WhatsApp:** canal de compartilhamento de listas de livros, com possibilidade de evolução da interface conforme decisão futura.
- **Amazon Kindle:** importação da biblioteca, sem solicitar credenciais.
- **Serviços bibliográficos:** identificação e enriquecimento dos dados dos livros.
- **Inteligência artificial:** conversa, interpretação de solicitações e recomendações.
- **Serviços de áudio:** recurso futuro, fora dos requisitos essenciais do primeiro lançamento.
- **Amazon Brasil, lojas e catálogos:** consulta sob demanda de preços, ofertas e livros gratuitos.
- **Banco de dados:** armazenamento persistente e isolado por usuário.

As integrações devem ser independentes sempre que possível, para permitir substituição de fornecedores sem reconstruir todo o produto.

## 5. Regras de dados e segurança

- Cada registro deve estar associado ao usuário correto.
- Consultas e alterações devem respeitar o isolamento entre usuários.
- Livros duplicados devem ser identificados antes de novos cadastros.
- A identificação de um livro deve considerar título, autor, ISBN e edição quando disponíveis.
- O histórico não deve ser apagado silenciosamente.
- Dados externos devem ser tratados como informações sujeitas a atualização.
- Tokens e credenciais devem permanecer em variáveis de ambiente ou armazenamento seguro.
- Senhas e cookies da Amazon nunca devem ser solicitados ou armazenados.
- A importação Kindle deve utilizar mecanismos autorizados e a sessão autenticada do próprio usuário.
- Erros de integração devem ser comunicados sem expor informações sensíveis.

## 6. Roadmap de evolução

### Fase 1 — Biblioteca confiável
- Importação Kindle.
- Cadastro manual.
- Busca e detalhes.
- Status e filtros.
- Prevenção de duplicatas.
- Ajuda e orientação.

### Fase 2 — Progresso de leitura
- Livro atual.
- Página e percentual.
- Conclusão.
- Histórico.
- Metas.
- Estatísticas.

### Fase 3 — Diário de leitura
- Registros.
- Reflexões.
- Associação com livros e capítulos.
- Consulta, edição e exclusão.

### Fase 4 — Conversa natural e IA
- Interação sem comando específico.
- Interpretação de intenções.
- Contexto da biblioteca.
- Contexto do diário.
- Perguntas e recomendações.
- Proteção contra spoilers.

### Fase 5 — Catálogo, ISBN, preços, ofertas e livros gratuitos (essencial)
- Consulta por ISBN e enriquecimento bibliográfico.
- Consulta sob demanda de preços e promoções, priorizando Amazon Brasil.
- Busca sob demanda de livros gratuitos do dia.
- Personalização por gêneros, autores e interesses encontrados na biblioteca.
- Busca por gênero ou autor específico.
- Listas organizadas por gênero e compartilháveis pelo Telegram e WhatsApp.
- Links diretos, fonte e data/hora da consulta.
- Diferenciação verificável entre gratuidade e promoção temporária.
- Não realizar buscas automáticas nem enviar alertas espontâneos.

### Fase 6 — Hospedagem contínua
- Hospedagem adequada para o bot e a API.
- Inicialização automática.
- Monitoramento e logs.
- Persistência do banco.
- Backups.
- Recuperação após falhas.

### Fase 9 — Versão pessoal estável
- Testes completos.
- Documentação.
- Revisão de segurança.
- Tratamento de erros.
- Validação dos fluxos principais.

### Fase 10 — Onboarding multiusuário
- Cadastro e configuração de novos usuários.
- Bibliotecas isoladas.
- Importação ou início do zero.
- Testes com usuários beta.

### Fase 11 — Possibilidades futuras
- Interação por áudio, incluindo recebimento e transcrição de mensagens de voz e, futuramente, respostas em áudio.
- **Adicionar livros físicos por fotografia da capa**, com reconhecimento de título, autor e edição.
- Aplicativo móvel.
- API pública ou privada.
- Estante visual.
- Identificação de ISBN por câmera.
- Sincronização com outras plataformas.
- Novas formas de interação e organização da biblioteca.

Áudio e cadastro de livros físicos por fotografia da capa não são requisitos para o primeiro lançamento; ficam explicitamente adiados para uma fase futura.

A identificação por fotografia deverá apresentar os dados reconhecidos para confirmação do usuário antes de cadastrar. A imagem pode não ser suficiente para distinguir edições diferentes, portanto a confirmação será importante.

## 7. Critérios de conclusão

Uma funcionalidade só deve ser considerada concluída quando:

1. O comportamento esperado estiver implementado.
2. Os dados forem persistidos corretamente.
3. O isolamento entre usuários estiver garantido.
4. Os erros previsíveis forem tratados.
5. Houver testes automatizados adequados.
6. Integrações externas estiverem testadas com mocks e, quando necessário, com serviços reais.
7. A documentação estiver atualizada.
8. O fluxo estiver validado de ponta a ponta dentro do escopo previsto.

## 8. Princípio de desenvolvimento

O Bookkeeper deve evoluir em etapas pequenas, verificáveis e seguras.

Não devemos confundir código existente com funcionalidade concluída. Cada item do roadmap precisa ter seu estado real identificado: não iniciado, parcial, implementado, testado ou bloqueado por dependência externa.

A prioridade é construir uma ferramenta confiável, útil e agradável de usar — não simplesmente acumular comandos e funcionalidades.
