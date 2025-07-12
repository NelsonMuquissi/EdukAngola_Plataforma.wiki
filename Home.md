# 🎓 **EdukAngola - Plataforma Integrada de Educação e Gestão**

---

## ✨ **Visão Geral**

O **EdukAngola** é uma plataforma educacional e sistema de gestão completo que conecta:

- **Instituições de ensino** (escolas, universidades, centros de formação)
- **Estudantes** em busca de formação e qualificação
- **Empresas** e parceiros que valorizam certificados reconhecidos e aprendizagem prática.

Nosso objetivo é criar **um ecossistema educacional escalável**, que simplifica processos, profissionaliza instituições e oferece qualidade acadêmica de padrão internacional.

---

## 🚀 **Missão**

Promover o acesso ao conhecimento, a modernização da educação em Angola e a valorização de instituições de ensino por meio da tecnologia.

---

## 🎯 **Visão**

Ser a maior plataforma de gestão educacional e cursos online em Angola e expandir para outros países lusófonos.

---

## 🌍 **Público-Alvo**

- Universidades públicas e privadas
- Centros de formação profissional
- Escolas de ensino básico e secundário
- Alunos em busca de cursos de qualidade
- Empresas e organizações que valorizam formação contínua

---

## 🏆 **Diferenciais Competitivos**

✅ Gestão multi-filial e multi-permissão  
✅ Certificados com QR Code e validação pública  
✅ Trilhas de aprendizagem e gamificação  
✅ Preparado para provas práticas avançadas (ambientes virtuais)  
✅ Página pública profissional para cada instituição  
✅ Modular: pode ser usado como marketplace ou apenas como sistema interno (GestorEduka)

---

## 💼 **Objetivos Estratégicos**

1. Digitalizar a gestão educacional e reduzir burocracias
2. Tornar cursos acessíveis a todo território nacional
3. Elevar a credibilidade de instituições com certificados validados
4. Criar novas receitas para parceiros por meio de comissões e pacotes premium

---

## 🏗️ **Estrutura Técnica Resumida**

| Camada                    | Tecnologias                                    |
|---------------------------|------------------------------------------------|
| Backend                   | Django / Django Rest Framework                 |
| Frontend Web              | ReactJS / Next.js                              |
| Banco de Dados            | PostgreSQL                                     |
| Autenticação              | Django Auth + JWT (futuro)                     |
| Armazenamento Arquivos    | S3-compatible storage (AWS/Minio)              |
| Ambientes de Prova        | Docker / Kubernetes                            |
| Player de Vídeo           | Plyr + DRM                                     |

---

## 🟢 **Divisão Principal do Sistema**

O EdukAngola é composto por duas grandes áreas:


+-----------------------------------------------+
| Plataforma EdukAngola |
| (Ambiente Público e Área do Aluno) |
+-----------------------------------------------+
|
|----> Interface de Descoberta
|----> Inscrição Online
|----> Área do Aluno
|----> Área Básica do Professor
|----> Certificados Públicos


+-----------------------------------------------+
| GestorEduka |
| (Painel Administrativo da Instituição) |
+-----------------------------------------------+
|
|----> Gestão Completa da Instituição
|----> Multi-filial e permissões
|----> Provas, Tarefas e Correção
|----> Financeiro e Bolsas
|----> Relatórios Avançados




---

## 🟢 **Funcionalidades Detalhadas**

---

### 🎓 Plataforma EdukAngola (Marketplace + Aluno)

| Nº | Módulo                              | Descrição                                                                  |
|----|-------------------------------------|----------------------------------------------------------------------------|
| 1  | Catálogo de Cursos                  | Pesquisa e filtros detalhados: categoria, duração, preço, bolsa.          |
| 2  | Página Pública da Instituição       | Página personalizada com logo, cores, informações e cursos.               |
| 3  | Inscrição Online                    | Formulários completos com upload de documentos.                           |
| 4  | Conta do Aluno                      | Dashboard pessoal com inscrições, provas, progresso e certificados.       |
| 5  | Provas e Tarefas                    | Múltipla escolha, dissertativa e upload de arquivos.                      |
| 6  | Avaliação e Feedback                | Visualização das notas e comentários do professor.                        |
| 7  | Certificados e Validação            | Emissão de PDFs com QR Code e página de validação pública.                |
| 8  | Notificações                        | Emails e alertas de eventos importantes.                                  |
| 9  | Painel do Professor (Básico)        | Visualização de turmas e correção de provas.                              |
|10  | Histórico de Pagamentos (Offline)   | Histórico dos pagamentos processados manualmente pela instituição.        |
|11  | Sistema de Mensagens (futuro)       | Mensagens internas entre alunos e professores.                            |
|12  | Trilhas de Aprendizagem (futuro)    | Caminhos com badges e pré-requisitos.                                     |

---

### 🛠️ GestorEduka (Painel Administrativo)

| Nº | Módulo                             | Descrição                                                                  |
|----|------------------------------------|----------------------------------------------------------------------------|
| 1  | Cadastro da Instituição            | Dados gerais, logotipo, cores e perfil público.                           |
| 2  | Gestão de Filiais                  | Criar filiais, atribuir gestores e definir permissões.                     |
| 3  | Gestão de Perfis e Permissões      | Admin central, gestor de filial, secretaria, professor.                    |
| 4  | Cadastro de Cursos                 | Nome, descrição, preço, bolsa e filiais disponíveis.                       |
| 5  | Cadastro de Turmas                 | Horários, capacidade, professores vinculados.                             |
| 6  | Matrículas e Inscrições            | Aprovação manual ou automática.                                            |
| 7  | Gestão Financeira                  | Controle de mensalidades, bolsas, descontos e relatórios.                  |
| 8  | Gestão de Provas                   | Criação de questões, tarefas e definição de pontuação.                     |
| 9  | Correção e Avaliação               | Inserção de notas, feedback e finalização de provas.                       |
|10  | Emissão de Certificados            | Geração individual e em lote com histórico.                                |
|11  | Materiais Didáticos                | Upload de PDF, slides, vídeos e futuros conteúdos interativos.             |
|12  | Calendário e Horários              | Planejamento visual de turmas e atividades.                               |
|13  | Relatórios e Dashboards            | Estatísticas acadêmicas e financeiras detalhadas.                         |
|14  | Configuração de Notificações       | Modelos de email e eventos automáticos.                                    |
|15  | Personalização Visual              | Customização avançada da identidade visual do perfil público e painel.     |
|16  | Trilhas e Progressão (futuro)      | Caminhos de aprendizado e badges.                                          |
|17  | Avaliação por Pares (futuro)       | Sistema de peer review inspirado na Escola 42.                             |
|18  | Provas Práticas (futuro)           | Ambientes Docker/VM para exercícios hands-on.                              |

---

## ✨ **Futuras Integrações Planejadas**

- Multicaixa e Visa
- Gateways de pagamento internacionais
- APIs públicas para integração com ERPs educacionais
- Mobile App nativo
- Player de vídeo com DRM
- Marketplace de cursos de terceiros

---

## 💡 **Diagrama Resumido da Arquitetura**



    +-------------------+           +---------------------+
    |   Visitantes      |           |     Professores     |
    +-------------------+           +---------------------+
              \                             /
               \                           /
                V                         V
    +--------------------------------------------+
    |         Plataforma EdukAngola             |
    |--------------------------------------------|
    | - Catálogo de Cursos                      |
    | - Inscrição e Pagamentos Offline          |
    | - Conta do Aluno                          |
    | - Provas e Tarefas                        |
    | - Certificados                            |
    +--------------------------------------------+
                     |
    +----------------+-----------------+
                     |
                     V
    +--------------------------------------------+
    |              GestorEduka                   |
    |--------------------------------------------|
    | - Gestão de Cursos e Turmas               |
    | - Matrículas e Financeiro                 |
    | - Provas e Avaliações                     |
    | - Materiais Didáticos                     |
    | - Relatórios e Estatísticas               |
    +--------------------------------------------+




---

## 🏅 **Por que Escolher o EdukAngola?**

✅ Modular e Escalável  
✅ Preparado para Multi-Filial  
✅ Certificados com Validação Pública  
✅ Suporte a Provas Práticas Futuras  
✅ Marketplace Integrado  
✅ Foco no Sucesso do Aluno

---

## 📢 **Contato e Parcerias**

**Email:** emelsonmuquissi@gmail.com  
**Telefone:** +244 936 327 119   
**Telefone:** +244 923 908 353

---

**Atualizado em:** Julho/2025


