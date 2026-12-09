<div align="center">

# 🍕 Pizzaria D'Boa

**Protótipo de sistema de pedidos para pizzaria, em Django: o cliente monta a pizza (tamanho, sabores, entrega) e acompanha o pedido; a pizzaria gerencia tudo pelo painel admin.**

[![Django CI](https://github.com/betolara1/Pizzaria-D-Boa/actions/workflows/django.yml/badge.svg)](https://github.com/betolara1/Pizzaria-D-Boa/actions/workflows/django.yml)
![Python](https://img.shields.io/badge/Python_3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django_5-092E20?style=flat-square&logo=django&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

---

## 📌 Sobre o projeto

Pedido de pizza por telefone ou mensagem gera erro de anotação, demora e nenhum histórico. Este protótipo leva o pedido para a web: o cliente se cadastra, escolhe **tamanho e sabores**, diz se quer **entrega**, e o sistema **calcula o preço** e registra o pedido com status. A pizzaria cadastra cardápio, sabores e preços e muda o status dos pedidos pelo **Django Admin**.

---

## ✨ Funcionalidades

- **Cadastro e login** com o sistema de autenticação do Django.
- **Cardápio** com imagens cadastradas pela pizzaria.
- **Montagem do pedido:** tamanho (broto, pequena, média, grande), vários sabores e observação.
- **Preço calculado no servidor** pela tabela de preços por tamanho, com **taxa de entrega** quando o cliente escolhe entrega.
- **Meus pedidos:** histórico com status (pendente, em preparo, pronto, cancelado) e exclusão; o usuário só pode excluir os próprios pedidos.
- **Painel admin** para cardápio, sabores, preços, pedidos, contato e página "Sobre".
- Mensagens de sucesso e erro em todas as ações.

---

## 🏗️ Arquitetura

Padrão **MVT** do Django, dividido em 3 apps:

```mermaid
graph LR
    C((Cliente)) --> T[Templates<br/>HTML · CSS · JS]
    A((Pizzaria)) --> ADM[Django Admin]
    T --> H[homepage<br/>início · contato · sobre]
    T --> U[usuarios<br/>cadastro · login]
    T --> P[pedidos<br/>cardápio · pedido · meus pedidos]
    ADM --> P
    H & U & P --> DB[(SQLite)]
```

### Modelo de dados

```mermaid
erDiagram
    USER ||--o{ PEDIDOS : faz
    PEDIDOS }o--o{ SABORES : leva
    PRECO {
        char tamanho
        float preco
    }
    PEDIDOS {
        char tamanho
        char status
        char entrega
        float preco
    }
    CARDAPIO {
        image imagem
    }
```

| Decisão | Por quê |
|---|---|
| **Preço calculado no back-end** | O cliente não consegue alterar o valor do pedido pelo navegador |
| **Django Admin como painel da pizzaria** | Gestão completa sem construir telas internas |
| **Configuração por variáveis de ambiente** (`SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS`) | Nenhum segredo no código |

---

## 🛠️ Tecnologias

| Camada | Tecnologia |
|---|---|
| Back-end | Python 3.12 · Django 5 · Pillow |
| Banco | SQLite |
| Front-end | Django Templates · CSS · JavaScript |
| Testes / CI | Django TestCase · GitHub Actions (flake8 + testes) |
| Infra | Docker · Docker Compose |

---

## 🚀 Como executar

```bash
git clone https://github.com/betolara1/Pizzaria-D-Boa.git
cd Pizzaria-D-Boa
cp .env.example .env
docker compose up --build          # http://localhost:8000
```

Sem Docker:

```bash
python -m venv venv
venv\Scripts\activate              # Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser   # acesso ao painel /admin
python manage.py runserver
```

Depois, entre em `/admin` e cadastre sabores, preços e o cardápio.

---

## 🗺️ Rotas principais

| Rota | Tela |
|---|---|
| `/` · `/contatos/` · `/sobre/` | Páginas institucionais |
| `/usuarios/cadastro/` · `/usuarios/login/` | Cadastro e login |
| `/pedidos/cardapio/` | Cardápio |
| `/pedidos/pedido/` | Montar o pedido |
| `/pedidos/meuspedidos/` | Histórico e status |
| `/admin/` | Painel da pizzaria |

---

## 🧪 Testes e CI

9 testes com o **TestCase do Django**: cardápio, pedido com e sem login, fechamento do pedido, cadastro (sucesso e senhas diferentes) e login (sucesso e falha). O **GitHub Actions** roda flake8 e os testes a cada push.

```bash
python manage.py test
```

---

## 📂 Estrutura

```
├── pizzaria/     # configurações do projeto
├── homepage/     # início, contato e sobre
├── usuarios/     # cadastro, login e logout
├── pedidos/      # cardápio, pedidos, sabores e preços
├── templates/    # layout base e parciais
├── static/       # CSS, JS e arquivos do admin
└── Dockerfile · docker-compose.yml
```

---

## 👨‍💻 Autor

**Roberto Kantovitz Lara**, desenvolvedor Java Full Stack
[LinkedIn](https://www.linkedin.com/in/robertokantovitzlara) · [GitHub](https://github.com/betolara1)
