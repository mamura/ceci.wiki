# Documento de Levantamento de Requisitos

## Informações Gerais
- **Projeto:** Ceci Moments
- **Versão:** 1.0
- **Data:** 17/02/2025
- **Responsáveis:** Marcio Mota
- **Aprovadores:** Gustavo Canova | Vitor Cirilo

## Objetivo do documento
O objetivo deste documento é formalizar os requisitos necessários para o desenvolvimento do Aplicativo "Ceci Moments", garantindo que todas as partes envolvidas tenham uma compreensão clara e completa sobre as expectativas e necessidades.

## Descrição do Projeto
O Ceci Moments é um aplicativo de gerenciamento de fotos e eventos que permite aos usuários criar e organizar eventos. Dentro de cada evento, o usuário pode adicionar fotos e convidar pessoas para visualizá-las. Além disso, o sistema possui um recurso de reconhecimento facial, onde as pessoas convidadas podem acessar as fotos nas quais elas aparecem.
- **Visão Geral:** O sistema permitirá a criação e organização de eventos, a adição de fotos e a visualização de imagens pelos convidados. O reconhecimento facial automatizado facilita o acesso a fotos com base na presença dos convidados.
- **Escopo:** O escopo inclui a criação de eventos, a adição de fotos aos eventos, o envio de convites e a função de reconhecimento facial.
- **Stakeholders:** Usuários do aplicativo, desenvolvedores, designers de interface, gestores de produto.

## Requisitos Funcionais
| ID   | Descrição do Requisito                                                                                 | Prioridade | Dependências | Critérios de Aceitação                                                                        |
| ---- | ------------------------------------------------------------------------------------------------------ | ---------- | ------------ | --------------------------------------------------------------------------------------------- |
| [[RF01]] | O sistema deve permitir que o usuário crie um evento, definindo nome, data, local e descrição.         | Alta       | Nenhuma      | O evento deve ser criado com sucesso e exibido na lista de eventos do usuário.                |
| RF02 | O sistema deve permitir que o usuário adicione fotos a um evento específico.                           | Alta       | RF01         | O usuário deve ser capaz de adicionar várias fotos a um evento e visualizar as fotos.         |
| RF03 | O sistema deve permitir que o usuário convide outras pessoas para visualizar as fotos de um evento.    | Alta       | RF01         | O convite deve ser enviado por notificação ou email, e o convidado deve ter acesso ao evento. |
| RF04 | O sistema deve permitir que o convidado acesse o evento através do seu celular.                        | Alta       | RF03         | O convidado deve poder acessar as fotos do evento em seu dispositivo.                         |
| RF05 | O sistema deve utilizar reconhecimento facial para identificar fotos em que o convidado está presente. | Alta       | RF04         | O sistema deve identificar as fotos em que o convidado aparece e exibi-las automaticamente.   |
| RF06 | O sistema deve exibir as fotos para o convidado baseadas no reconhecimento facial.                     | Alta       | RF05         | O convidado deve visualizar apenas as fotos em que sua face foi reconhecida.                  |

## Requisitos Não Funcionais
| ID    | Descrição do Requisito                                                                                             | Prioridade | Critérios de Aceitação                                                                  |
| ----- | ------------------------------------------------------------------------------------------------------------------ | ---------- | --------------------------------------------------------------------------------------- |
| RNF01 | O sistema deve ser desenvolvido para plataformas iOS e Android.                                                    | Alta       | O aplicativo deve estar disponível em ambas as lojas (App Store e Google Play).         |
| RNF02 | O sistema deve ser capaz de processar e exibir até 5000 fotos por evento sem degradação perceptível de desempenho. | Alta       | O tempo de carregamento das fotos deve ser rápido e sem falhas.                         |
| RNF03 | O sistema deve garantir a segurança dos dados dos usuários, incluindo fotos e informações pessoais.                | Alta       | O sistema deve seguir normas de segurança como criptografia de dados e autenticação.    |
| RNF04 | O aplicativo deve ser fácil de usar, com uma interface intuitiva e amigável para usuários de todas as idades.      | Média      | O design deve ser aprovado por testes de usabilidade com diferentes perfis de usuários. |
| RNF05 | O sistema deve ser capaz de reconhecer e identificar rostos em fotos com uma taxa de precisão mínima de 95%        | Alta       | O sistema de reconhecimento facial deve ter alta precisão e retornar fotos corretas.    |

## Restrições
- **Tecnológicas**: O sistema deve ser compatível com os sistemas operacionais iOS 12+ e Android 8.0+.
- **Orçamentárias**: Limitação de recursos para treinamento do algoritmo de reconhecimento facial, o que pode exigir uso de tecnologias de terceiros.
- **Tempo**: O prazo para lançamento do MVP (Minimum Viable Product) é de 6 meses após o início do desenvolvimento.

## Funcionalidades Prioritárias
- **Criação de eventos**: Funcionalidade principal que permite ao usuário criar e organizar eventos.
- **Adição de fotos**: Permite ao usuário adicionar fotos a eventos específicos.
- **Convite a convidados**: Permite que o usuário convide outras pessoas para visualizar as fotos.
- **Reconhecimento facial**: Funcionalidade que identifica as fotos em que o convidado está presente.

## Requisitos Não Funcionais 

| ID    | Descrição do Requisito                                         | Prioridade | Critérios de Aceitação                                                               |
| ----- | -------------------------------------------------------------- | ---------- | ------------------------------------------------------------------------------------ |
| RNF01 | O sistema deve ser capaz de suportar 1000 usuários simultâneos | Alta       | O sistema deve ser testado para garantir que 1000 usuários possam acessar sem falhas |

## Restrições

- **Tecnológicas**: [Quais tecnologias devem ser usadas ou evitadas]
- **Legais e Regulamentares**: [Exigências legais que precisam ser seguidas]
- **Orçamentárias**: [Limitações de orçamento, se houver]
- **Tempo**: [Prazos importantes]

## Funcionalidades Prioritárias 
Aqui são destacadas as funcionalidades mais importantes para o sucesso do projeto, com base na priorização de stakeholders.

- **Funcionalidade 1**: [Descrição da funcionalidade]
- **Funcionalidade 2**: [Descrição da funcionalidade]

## Casos de Uso 
Descrever os principais casos de uso do sistema, com seus fluxos de trabalho.

Exemplo de Caso de Uso:

- **Caso de Uso**: Cadastro de Usuário
    - **Ator**: Usuário
    - **Fluxo Principal**:
        1. O usuário entra na página de cadastro.
        2. O usuário preenche os dados obrigatórios.
        3. O sistema valida os dados.
        4. O sistema confirma o cadastro.
    - **Fluxo Alternativo**:
        1. O usuário não preenche um campo obrigatório.
        2. O sistema exibe mensagem de erro.

## Glossário
Definir termos técnicos ou palavras específicas usadas no documento que podem não ser claras para todos os envolvidos no projeto.

## Aprovação
Os documentos dispostos nesse wiki já foram previamente aprovados pelas partes responsáveis.
