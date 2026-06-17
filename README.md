# 👕 VibeWear — Premium E-Commerce Application

[![Django Version](https://shields.io)](https://djangoproject.com)
[![PostgreSQL](https://shields.io)](https://neon.tech)
[![HTMX](https://shields.io)](https://htmx.org)
[![OAuth2](https://shields.io)](https://google.com)

A **VibeWear** é uma plataforma de e-commerce de streetwear autoral desenvolvida sob uma arquitetura de alta performance, unindo a robustez do ecossistema de dados do **Django 6** à reatividade ultraveloz em milissegundos do **HTMX**. O sistema elimina a necessidade de frameworks pesados no front-end, processando transações complexas, cupons dinâmicos e autenticação de ponta a ponta sem um único refresh de página (F5).

---

## ⚡ Realizações Técnicas Implementadas

### Fase 1: Fundação, Conectividade e Segurança 🔐
* **Ambiente Isolado:** Arquitetura limpa utilizando ambientes virtuais (`venv`) com gerenciamento de dependências via `requirements.txt`.
* **Persistência em Nuvem Real:** Substituição do SQLite local por um banco relacional **PostgreSQL** hospedado na nuvem (**Neon.tech**), utilizando conexões obrigatoriamente criptografadas via **SSL**.
* **Blindagem de Variáveis:** Integração do ecossistema `python-dotenv` para isolamento de credenciais mestre (`SECRET_KEY`, acessos ao banco e chaves de API), impedindo qualquer tipo de vazamento no código versionado.

### Fase 2: Arquitetura do Catálogo de Produtos 🗄️
* **Modelagem Relacional Avançada:** Criação de tabelas com chaves estrangeiras para o gerenciamento rigoroso de `Categoria`, `Camiseta` (com controle estrito de tamanhos, preços e status ativo) e `Cupom`.
* **Backoffice Operacional:** Customização completa do Django Admin com filtros de busca avançados, paginação e interfaces de edição rápida para atualização de estoque e preços.

### Fase 3 & 4: Motor de Carrinho Dinâmico, Cupons e Identidade Google 🧙‍♂️
* **Carrinho Assíncrono com HTMX:** Integração local do HTMX resolvendo conflitos de MIME types do Windows. Adição e alteração de itens processadas diretamente via cabeçalhos e respostas parciais HTTP.
* **Segurança Matemática em Cupons:** Algoritmo em Python desenvolvido com coerção explícita de tipos (`float` / `Decimal`) contra erros clássicos de divisão por zero e arredondamentos flutuantes em transações comerciais.
* **Fusão de Sessão Pós-Login (Mágica Técnica):** Desenvolvimento de um mecanismo baseado em **Django Signals** (`user_logged_in`). Quando um cliente anônimo monta um carrinho e clica em **"Entrar com o Google (OAuth2)"**, o backend captura a sessão temporária, rotaciona a ID por segurança e amarra as camisetas escolhidas e cupons aplicados à conta Google recém-conectada automaticamente.

### Fase 5: Checkout Comercial e Congelamento Histórico de Preços 💳
* **Arquitetura de Auditoria Financeira:** Criação das tabelas `Pedido` e `ItemPedido`. No ato do fechamento do pedido, o sistema executa um **congelamento histórico de preços**, salvando textualmente o nome do produto e o valor exato vendido naquele dia. Isso blinda o faturamento histórico contra futuras alterações de preços feitas pelo administrador.
* **Validação de Estoque Físico:** Lógica contra concorrência para impedir estoque negativo e simulação realista de aprovação de pagamentos assíncronos via componentes dinâmicos.
* **Pós-Venda Interativo:** Painel "Meus Pedidos" onde o cliente acompanha o status do pedido em tempo real e confirma o recebimento do pacote via gatilhos HTMX.

---

## 🛠️ Tecnologias Utilizadas

* **Back-end:** Python 3.x, Django 6.x (MVC/MVT)
* **Banco de Dados:** PostgreSQL (Serverless via Neon.tech)
* **Front-end Dinâmico:** HTMX (AJAX nativo baseado em atributos HTML)
* **Autenticação:** Django Allauth + Google Cloud Platform (OAuth 2.0 API)
* **Segurança:** Python-Dotenv, Criptografia SSL integrada ao Banco de Dados

---

## 📂 Estrutura Estratégica de Pastas

```text
vibewear-django-ecommerce/
│
├── produtos/            # Aplicativo principal (Models comerciais, Views HTMX, Signals)
│   ├── migrations/      # Histórico de evolução do banco PostgreSQL
│   ├── models.py        # Modelagem do Catálogo, Pedidos e Auditoria Histórica
│   ├── signals.py       # Algoritmo de fusão assíncrona do carrinho pós-login
│   └── views.py         # Controladores lógicos e endpoints HTMX
│
├── setup/               # Pasta de configuração master do projeto
│   ├── settings.py      # Configuração global, Allauth OAuth2 e variáveis .env
│   └── urls.py          # Roteamento unificado e centralizado de endpoints
│
├── templates/           # Interfaces globais da aplicação (Herança de blocos)
│   ├── account/         # Overrides visuais das páginas nativas do Allauth
│   ├── base.html        # Layout mãe estrutural da plataforma
│   ├── index.html       # Vitrine reativa movida a HTMX
│   └── checkout.html    # Tela de fechamento com auditoria financeira
│
├── .env                 # ARQUIVO CRÍTICO - Variáveis de ambiente isoladas (Ignorado no Git)
├── .gitignore           # Filtro de segurança de versionamento
└── manage.py            # Utilitário de linha de comando do Django
```

---

## ⚙️ Como Executar o Projeto Localmente

1. **Clone o repositório:**
   ```bash
   git clone https://github.com
   cd vibewear-django-ecommerce
   ```

2. **Crie e ative o ambiente virtual (venv):**
   ```bash
   python -m venv venv
   # No Windows:
   .\venv\Scripts\activate
   # No Linux/Mac:
   source venv/bin/activate
   ```

3. **Instale as dependências oficiais do projeto:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure o seu arquivo de credenciais secretas:**
   Crie um arquivo chamado `.env` na raiz do projeto e preencha com as suas chaves do banco Neon e chaves OAuth do Google Cloud Console:
   ```env
   DB_NAME=neondb
   DB_USER=seu_usuario_owner
   DB_PASSWORD=sua_senha_neon
   DB_HOST=seu-link-pooler.neon.tech
   DB_PORT=5432
   SECRET_KEY=sua_django_secret_key
   GOOGLE_CLIENT_ID=seu_id_gerado_no_://googleusercontent.com
   GOOGLE_SECRET=sua_chave_secreta_do_google
   ```

5. **Execute as migrações para mapear o banco relacional:**
   ```bash
   python manage.py migrate
   ```

6. **Inicie o servidor de desenvolvimento local:**
   ```bash
   python manage.py runserver
   ```
   Acesse a aplicação em: `http://127.0.0`
