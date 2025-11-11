# 🪙 MoneyTrack — Wiki Técnica

## 📘 Visão Geral

O MoneyTrack é uma plataforma digital voltada para o controle e organização de finanças pessoais, com foco em gestão de gastos e otimização fiscal.
O sistema foi projetado para auxiliar usuários no acompanhamento de suas despesas e receitas, proporcionando relatórios interativos, painéis dinâmicos e uma experiência de uso intuitiva.

Entre suas principais capacidades, destacam-se:

* Registro e categorização de despesas;
* Visualização de gastos por categoria e tipo de pagamento;
* Geração de relatórios e gráficos para análise financeira;
* Módulo de apoio à declaração de Imposto de Renda, com base nas regras fiscais vigentes.

O projeto foi desenvolvido como parte de um portfólio acadêmico do curso de Engenharia de Software no Centro Universitário Católica de Santa Catarina, sob autoria de Antonio Favarin Freire.


***

## 🧭 Objetivos do Projeto

### 🎯 Objetivos Primários

* Gestão Financeira Estruturada:
Registro de ganhos e despesas, categorizados como fixos, variáveis e recorrentes.

* Controle Fiscal Simplificado:
Identificação e acompanhamento de despesas dedutíveis (saúde, educação, previdência).

* Relatórios e Análises:
Exibição de dashboards e gráficos para acompanhamento da saúde financeira.


### 💡 Objetivos Secundários

* Educação Financeira:
Incentivo à organização pessoal por meio da visualização de gastos e metas.

* Usabilidade e Acessibilidade:
Interface moderna, responsiva e acessível a diferentes perfis de usuários.

* Segurança e Conformidade:
Proteção de dados pessoais e financeiros com autenticação e criptografia.


***

## 👥 Personas e Casos de Uso

* Júlia Menezes (28 anos, designer freelancer)
Utiliza a plataforma para controlar despesas mensais e preparar-se para a declaração anual.

* Carlos Alberto (42 anos, analista de TI)
Acompanha o orçamento familiar, gastos fixos e relatórios dedutíveis.

* Mariana Lopes (22 anos, estudante universitária)
Aprende sobre controle financeiro e estabelece metas pessoais de economia.


***

## ⚙️ Especificação Técnica

### 🔐 Requisitos Funcionais (Resumo)

* Autenticação: Login, cadastro, edição e exclusão de conta;
* Dashboard: Exibição de gastos mensais, atualizações e registros;
* Despesas: Registro de gastos comuns, de cartão e recorrentes;
* Categorização Fiscal: Marcação de despesas dedutíveis e upload de comprovantes (Desenvolvimento Futuro);
* Alertas Fiscais: Notificações sobre limites dedutíveis e prazos de declaração (Desenvolvimento Futuro);
* Integração com Bancos: Integração para registros de gastos diretamente do banco do usuário (Desenvolvimento Futuro).


### ⚡ Requisitos Não Funcionais

* Segurança: Criptografia de dados sensíveis, proteção contra injeções SQL, XSS e CSRF.
* Disponibilidade: Uptime de 99,5% e backup automático diário.
* Usabilidade: Interface consistente, responsiva e intuitiva.
* Manutenibilidade: Código modular e documentação técnica clara.
* Atualização Fiscal: Regras fiscais atualizáveis sem recompilação.


***

## 🧩 Arquitetura do Sistema

O projeto adota uma arquitetura baseada em microserviços e segue o padrão MVC (Model-View-Controller).

### 🧱 Componentes Principais

* Frontend (Vue.js + TypeScript):
Interface de usuário responsiva, com dashboards e formulários dinâmicos.

* Backend (Node.js + NestJS):
Responsável pela lógica de negócios, autenticação e controle de gastos.

* Banco de Dados (PostgreSQL):
Armazena usuários, despesas e configurações fiscais.

* Comunicação via REST API:
O frontend consome endpoints RESTful expostos pelo backend.


### 🧮 Modelos C4

* Contexto: Plataforma web para controle e análise financeira pessoal.
* Contêineres: Cliente Web, Servidor de Aplicação e Banco de Dados.
* Componentes: Autenticação, Gestão de Despesas e Relatórios Fiscais.
* Código: Estruturado em módulos reutilizáveis e fortemente tipados.


***

## 🧠 Considerações de Design

O design do MoneyTrack prioriza modularidade, segurança e experiência do usuário.
A adoção de frameworks modernos e de um fluxo bem definido de autenticação (via JWT) garante uma experiência fluida e protegida.

Fluxogramas e diagramas conceituais foram elaborados para apoiar o design e podem ser consultados em:

[Fluxograma do Sistema](https://drive.google.com/file/d/14-SfyVIjdJsB6RPFrIGjOEJfj1odM9MX/view?usp=drive_link )

[Diagrama UML](https://drive.google.com/file/d/1b61dBcy8cjYJVQbdZLlLv92IJXAYox2g/view?usp=drive_link)

[Diagrama de Sequência](https://drive.google.com/file/d/14-SfyVIjdJsB6RPFrIGjOEJfj1odM9MX/view?usp=drive_link)


***

## 🧰 Stack Tecnológica

Frontend: Vue.js
Backend: Node.js
Banco de Dados: MySQL
Autenticação: JSON Web Tokens (JWT)
Versionamento: Git + GitHub
Gerenciamento de projeto: Trello
Testes Automatizados: Vitest
IDE: Visual Studio Code


***

## 🔒 Considerações de Segurança

* Autenticação e Autorização: Baseada em JWT.
* Criptografia: Dados sensíveis protegidos com algoritmos modernos.
* Validação: Sanitização de entrada e saída.
* Auditoria: Logs de ações críticas e monitoramento contínuo.
* Conformidade: Adequação às boas práticas de segurança de aplicações web.


***

## 📚 Referências Técnicas

[Vue.js Documentation](https://vuejs.org/)

[NODE.JS Framework](https://nodejs.org/docs/latest/api/)

[JWT.io Documentation](https://jwt.io/introduction/)

[MySQL Documentation](https://dev.mysql.com/doc/)

[GitHub Guides](https://guides.github.com/)

[Trello User Guide](https://trello.com/en-US/guide)








