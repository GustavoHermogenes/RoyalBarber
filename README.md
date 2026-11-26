<p align="center">
  <img src="banner.svg" width="100%" alt="Royal Barber"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PHP-8.0-000000?style=for-the-badge&logo=php&logoColor=FF6D24"/>
  <img src="https://img.shields.io/badge/Laravel-9-000000?style=for-the-badge&logo=laravel&logoColor=FF6D24"/>
  <img src="https://img.shields.io/badge/MySQL-000000?style=for-the-badge&logo=mysql&logoColor=FF6D24"/>
  <img src="https://img.shields.io/badge/Bootstrap-000000?style=for-the-badge&logo=bootstrap&logoColor=FF6D24"/>
</p>

---

## <img src="https://img.shields.io/badge/-%20-FF6D24?style=flat-square" height="15" align="absmiddle"/> Sobre o projeto

O **Royal Barber** é uma aplicação web completa para barbearias, desenvolvida em **Laravel**. Ela une o site institucional da barbearia a um sistema interno de gestão, com **agendamento online**, controle de **serviços, horários, produtos e vendas**, e painéis específicos para cada perfil de usuário.

---

## <img src="https://img.shields.io/badge/-%20-FF6D24?style=flat-square" height="15" align="absmiddle"/> Funcionalidades

**Site institucional**
- Páginas de início, sobre, cortes e serviços (barba, coloração, cuidados e tratamento)
- Página de contato
- Cadastro e login de clientes

**Painel do gerente**
- Cadastro e edição de funcionários (barbeiros)
- Gestão de serviços, com ativação e desativação
- Gestão de horários de atendimento
- Controle de produtos e alerta de itens esgotados
- Registro de vendas
- Gestão de clientes (ativar e desativar) e visão geral dos agendamentos

**Painel do barbeiro**
- Agenda de compromissos
- Registro de vendas e atendimentos
- Edição de perfil

**Painel do cliente**
- Agendamento com calendário e consulta de horários e barbeiros disponíveis
- Lista de compromissos marcados
- Edição de perfil

**Recursos técnicos**
- Controle de acesso por perfil via middleware (`gerente`, `barbeiro`, `cliente`)
- Registro de log de acessos
- Envio de e-mails de confirmação de agendamento para cliente e funcionário

---

## <img src="https://img.shields.io/badge/-%20-FF6D24?style=flat-square" height="15" align="absmiddle"/> Identidade visual

| Cor | Hex | Uso |
|:---:|:---:|:---|
| <img src="https://img.shields.io/badge/-%20%20%20%20%20%20-FF6D24?style=flat-square"/> | `#FF6D24` | Cor principal (destaques, botões) |
| <img src="https://img.shields.io/badge/-%20%20%20%20%20%20-D35C20?style=flat-square"/> | `#D35C20` | Variação para hover |
| <img src="https://img.shields.io/badge/-%20%20%20%20%20%20-000000?style=flat-square"/> | `#000000` | Fundo e contraste |
| <img src="https://img.shields.io/badge/-%20%20%20%20%20%20-FFFFFF?style=flat-square"/> | `#FFFFFF` | Textos e fundos claros |

**Tipografia:** Roboto

---

## <img src="https://img.shields.io/badge/-%20-FF6D24?style=flat-square" height="15" align="absmiddle"/> Como executar

**Pré-requisitos:** PHP 8.0+, Composer e MySQL.

```bash
# Clonar o repositório
git clone https://github.com/GustavoHermogenes/RoyalBarber.git
cd RoyalBarber

# Instalar as dependências
composer install

# Configurar o ambiente
cp .env.example .env
php artisan key:generate
# Ajuste as credenciais do banco de dados e do e-mail no arquivo .env

# Criar as tabelas
php artisan migrate

# Iniciar o servidor
php artisan serve
```

A aplicação estará disponível em `http://localhost:8000`.

---

## <img src="https://img.shields.io/badge/-%20-FF6D24?style=flat-square" height="15" align="absmiddle"/> Autor

<p>
  <b>Gustavo Hermogenes</b> — Desenvolvedor Full Stack<br/><br/>
  <a href="https://github.com/GustavoHermogenes" target="_blank"><img src="https://img.shields.io/badge/GitHub-000000?style=for-the-badge&logo=github&logoColor=FF6D24"/></a>
  <a href="https://www.linkedin.com/in/gustavohermogenes/" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-000000?style=for-the-badge&logo=linkedin&logoColor=FF6D24"/></a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF6D24,100:000000&height=100&section=footer" width="100%"/>
</p>
