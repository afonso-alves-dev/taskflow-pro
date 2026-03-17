# 🚀 TaskFlow Pro

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)
![Node](https://img.shields.io/badge/node.js-18+-green)
![License](https://img.shields.io/badge/license-MIT-blue)

Sistema completo de gerenciamento de tarefas com foco em produtividade, organização e experiência do usuário.

---

## 📸 Preview

*(adicione screenshots aqui futuramente)*

---

## 🌐 Demo

👉 Em breve

---

## 📌 Sobre o projeto

O **TaskFlow Pro** é uma aplicação fullstack que permite ao usuário gerenciar tarefas de forma prática e eficiente.

Este projeto foi desenvolvido com foco em:

* Arquitetura organizada
* Código limpo
* Separação entre frontend e backend
* Escalabilidade

---

## 🧠 Funcionalidades

* ✅ Criar tarefas
* ✅ Listar tarefas
* ✅ Editar tarefas
* ✅ Remover tarefas
* ⏳ Marcar como concluída

---

## 🛠️ Tecnologias

### Backend

* Node.js
* Express

### Frontend

* HTML
* CSS
* JavaScript

---

## 🧱 Estrutura do projeto

```
taskflow-pro/
│
├── backend/
│   ├── app.js
│   ├── routes/
│   ├── controllers/
│   └── models/
│
├── frontend/
│   ├── index.html
│   ├── styles.css
│   └── app.js
│
└── README.md
```

---

## 🔌 API

### Criar tarefa

```http
POST /tasks
```

**Body:**

```json
{
  "title": "Estudar Node.js",
  "completed": false
}
```

### Listar tarefas

```http
GET /tasks
```

### Atualizar tarefa

```http
PUT /tasks/:id
```

### Deletar tarefa

```http
DELETE /tasks/:id
```

---

## ▶️ Como rodar o projeto

### 1. Clone o repositório

```bash
git clone https://github.com/seu-usuario/taskflow-pro.git
```

### 2. Instale o backend

```bash
cd backend
npm install
```

### 3. Inicie o servidor

```bash
node app.js
```

### 4. Rode o frontend

Abra o arquivo `index.html` no navegador.

---

## ☁️ Deploy

Sugestões:

* Frontend: Vercel
* Backend: Render ou Railway

---

## 📈 Roadmap

* 🔐 Autenticação (JWT)
* 🗂️ Categorias de tarefas
* 📊 Dashboard
* 🌙 Dark mode
* 📱 Responsividade

---

## 🤝 Contribuição

1. Fork o projeto
2. Crie uma branch (`git checkout -b feature/minha-feature`)
3. Commit (`git commit -m 'feat: minha feature'`)
4. Push (`git push origin minha-feature`)
5. Abra um Pull Request

---

## 📄 Licença

Este projeto está sob a licença MIT.

---

## 👨‍💻 Autor

afonso alves
---

