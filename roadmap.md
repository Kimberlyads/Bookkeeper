# Roadmap do Bookkeeper

Este é o plano de desenvolvimento do Bookkeeper. Vamos avançar por etapas e validar cada fase antes de considerar o bot pronto.

## 1. Biblioteca confiável — fase atual
- [ ] Conferir a importação do Kindlogger e enriquecer os dados disponíveis
- [ ] Corrigir busca, detalhes e filtros de livros
- [ ] Revisar status de leitura e evitar duplicatas
- [ ] Atualizar os comandos de ajuda

## 2. Progresso de leitura
- [ ] Registrar livro atual, página e percentual
- [ ] Marcar livros como concluídos e registrar datas
- [ ] Histórico, metas e estatísticas

## 3. Diário de leitura
- [ ] Registrar pensamentos e reflexões
- [ ] Vincular registros a livros/capítulos
- [ ] Editar, excluir e consultar registros

## 4. Conversa com IA
- [ ] Perguntas sobre livros e biblioteca
- [ ] Usar contexto das leituras e reflexões
- [ ] Recomendações com cuidado com spoilers e confiabilidade

## 5. Catálogo, ISBN, preços, ofertas e livros gratuitos (essencial)
- [ ] Consultar ISBN e enriquecer dados bibliográficos, com confirmação antes do cadastro
- [ ] Consultar preços e promoções somente quando o usuário pedir
- [ ] Buscar livros gratuitos do dia somente quando o usuário pedir, priorizando Amazon Brasil
- [ ] Personalizar resultados com gêneros, autores e interesses identificados na biblioteca
- [ ] Permitir pesquisa por gênero ou autor específico
- [ ] Organizar listas por gênero e permitir compartilhar a lista completa ou filtrada
- [ ] Compartilhar listas pelo Telegram e WhatsApp, em formato legível mesmo para quem não usa o Bookkeeper
- [ ] Incluir título, autor, gênero quando conhecido, formato, preço/condição, fonte, link direto e data/hora da consulta
- [ ] Diferenciar gratuidade real de promoção temporária e nunca afirmar gratuidade sem verificar
- [ ] Não executar buscas automáticas nem enviar alertas espontâneos

## 6. Hospedagem contínua (sempre ligado)
- [ ] Escolher uma hospedagem em nuvem adequada
- [ ] Configurar o bot para iniciar automaticamente e funcionar sem o computador ligado
- [ ] Configurar reinicialização em caso de falha e monitoramento por logs
- [ ] Garantir persistência e backups do banco de dados
- [ ] Testar a operação contínua antes de considerar a etapa concluída

## 9. Versão pessoal estável
- [ ] Testes finais, documentação e backups
- [ ] Revisar segurança e tratamento de erros

## 10. Onboarding multiusuário
- [ ] Bibliotecas isoladas e privacidade
- [ ] Importar biblioteca ou começar do zero
- [ ] Testar com usuários beta

## 11. Possibilidades futuras
- [ ] Interação por áudio: receber e transcrever mensagens de voz, ditado para o diário e, futuramente, respostas em áudio
- [ ] Cadastro de livros físicos por fotografia da capa, com reconhecimento e confirmação dos dados
- [ ] Aplicativo móvel e API
- [ ] Estante visual e leitura de ISBN pela câmera
- [ ] Sincronização entre plataformas

**Fora do primeiro lançamento:** áudio e cadastro por fotografia da capa.

**Princípio:** não lançar uma versão incompleta. Cada etapa será testada antes de avançar.