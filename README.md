# 📱 SocialDev – Feed & Insights

O **SocialDev** é um aplicativo mobile desenvolvido em React Native que simula uma mini rede social de insights para desenvolvedores. O projeto consome postagens de uma API REST pública e permite ao usuário interagir com o conteúdo, salvando posts favoritos e adicionando anotações personalizadas em tempo real.

---

## 🚀 Tecnologias Utilizadas

O projeto foi construído utilizando as seguintes tecnologias e serviços:

* **React Native** (com Expo) – Framework para desenvolvimento mobile cross-platform.
* **JSONPlaceholder API** – API REST falsa para consumo e listagem dos posts iniciais (`/posts` e `/users`).
* **Firebase (Firestore)** – Banco de dados NoSQL em tempo real utilizado para persistir os posts favoritados e as anotações do usuário.
* **React Navigation** – Gerenciamento de rotas e navegação entre as telas de Feed e Favoritos.

---

## 🎨 Interface e Design

O aplicativo conta com um design moderno, limpo e focado na experiência do desenvolvedor, utilizando uma paleta de cores interna baseada em **tons de roxo e lilás** para destacar elementos de interação (como botões de favoritar, badges e navegação).

### Funcionalidades Principais:
* **Visualização de Feed:** Listagem de posts assíncrona consumida diretamente da API.
* **Sistema de Favoritos:** Persistência de dados imediata no Firebase Firestore ao curtir um post.
* **Insights Pessoais:** Espaço para criar, editar ou excluir anotações privadas dentro de cada post salvo.

---

## 🛠️ Como Executar o Projeto

### Pré-requisitos
Antes de começar, você vai precisar ter instalado em sua máquina o **Node.js**, o gerenciador de pacotes (**npm** ou **yarn**) e o **Expo CLI** (opcional, pode ser executado via npx).

### 1. Clonar o Repositório
```bash
git clone [https://github.com/seu-usuario/socialdev.git](https://github.com/seu-usuario/socialdev.git)
cd socialdev
