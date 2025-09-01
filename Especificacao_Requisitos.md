---
title: Especificação de Requisitos de Software (ERS)
---

# 1. Introdução

Este documento descreve os requisitos do sistema de gerenciamento de
projetos, equipes, usuários e tarefas. O objetivo é fornecer uma visão
clara e detalhada das funcionalidades e restrições do software,
garantindo que o desenvolvimento atenda às necessidades propostas.

# 2. Descrição Geral

O sistema será desenvolvido em Java, utilizando Swing para interface
gráfica e MySQL como banco de dados. O padrão arquitetural adotado será
o MVC (Model-View-Controller).

## 2.1 Perspectiva do Produto

O sistema permitirá o gerenciamento completo de usuários, equipes,
projetos e tarefas, com autenticação e relatórios de desempenho.

## 2.2 Funções do Produto

• Cadastro e gerenciamento de usuários\
• Cadastro e gerenciamento de projetos\
• Cadastro e gerenciamento de equipes\
• Alocação de equipes em projetos\
• Cadastro e gerenciamento de tarefas\
• Relatórios de andamento e desempenho\
• Tela de login com autenticação no banco de dados

## 2.3 Tipos de Usuários

• Administrador\
• Gerente de Projeto\
• Colaborador

# 3. Requisitos Funcionais

-   RF01 -- O sistema deve permitir o cadastro de usuários com nome
    completo, CPF, e-mail, cargo, login e senha.

-   RF02 -- O sistema deve permitir a autenticação de usuários com
    validação no banco de dados.

-   RF03 -- O administrador deve poder cadastrar, editar e excluir
    projetos.

-   RF04 -- O sistema deve permitir vincular equipes a projetos.

-   RF05 -- O sistema deve permitir o cadastro de tarefas vinculadas a
    um projeto.

-   RF06 -- O gerente deve poder visualizar relatórios de andamento dos
    projetos.

-   RF07 -- O colaborador deve visualizar as tarefas atribuídas a ele.

-   RF08 -- O sistema deve permitir alteração de status de tarefas
    (pendente, em execução, concluída).

# 4. Requisitos Não Funcionais

-   RNF01 -- O sistema deve armazenar senhas de forma segura.

-   RNF02 -- A interface deve ser amigável e de fácil navegação.

-   RNF03 -- O sistema deve suportar pelo menos 100 usuários
    cadastrados.

-   RNF04 -- O tempo de resposta para login não deve ultrapassar 3
    segundos.

-   RNF05 -- O sistema deve utilizar arquitetura MVC.

# 5. Regras de Negócio

-   RN01 -- Todo projeto deve ter um gerente responsável.

-   RN02 -- Uma tarefa só pode ser cadastrada em um projeto ativo.

-   RN03 -- Se um projeto for cancelado, suas tarefas são
    automaticamente canceladas.

-   RN04 -- Apenas administradores podem cadastrar novos usuários.

# 6. Glossário

• Usuário: Pessoa cadastrada no sistema com login e senha.\
• Administrador: Usuário com permissão total sobre o sistema.\
• Gerente: Usuário responsável por gerenciar projetos e equipes.\
• Colaborador: Usuário responsável pela execução de tarefas.\
• Projeto: Conjunto de tarefas com data de início, término e status.\
• Equipe: Grupo de colaboradores alocados a um ou mais projetos.\
• Tarefa: Atividade vinculada a um projeto e atribuída a um colaborador.
