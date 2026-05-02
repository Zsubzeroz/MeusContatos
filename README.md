# Meus Contatos 📱

Um aplicativo desktop desenvolvido em **C#** com **Windows Forms** que permite gerenciar uma agenda de contatos completa. O projeto foi estruturado utilizando ADO.NET DataSets para persistência de dados.

---

## 🚀 Funcionalidades

O projeto **Meus Contatos** oferece uma interface simples e intuitiva para o gerenciamento de informações de contatos, incluindo:

- **Identificação Única**: Cada contato possui um código identificador.
- **Nome Completo**: Campo para armazenar o nome do contato.
- **Telefone**: Campo de contato telefônico.
- **Data de Aniversário**: Seleção de datas via componente interativo de calendário (`DateTimePicker`).
- **Marcação de Família**: Checkbox para indicar se o contato pertence ao círculo familiar (`É da família`).
- **Navegação e CRUD**: Barra de ferramentas superior (`BindingNavigator`) para adicionar, remover, salvar e navegar pelos registros cadastrados.

---

## 🛠️ Tecnologias Utilizadas

- **Linguagem**: C# (v7.0+)
- **Framework**: .NET Framework 4.5
- **Interface Gráfica**: Windows Forms
- **Persistência de Dados**: SQL Server / Localhost SQLEXPRESS

---

## 📁 Estrutura do Projeto

Abaixo estão descritos os principais arquivos do projeto:

- `frmPrincipal.cs`: Tela principal da aplicação contendo os campos de cadastro e a barra de navegação de registros.
- `AgendaDeContatosDataSet.xsd`: Definição de esquema do DataSet tipado para manipulação dos dados da tabela de Contatos.
- `App.config`: Configurações da aplicação, incluindo a string de conexão para a base de dados SQL Server (`AgendaDeContatos`).
- `Imagens/`: Recursos visuais e ícones utilizados no formulário.

---

## 🖥️ Como Executar o Projeto

Existem duas formas principais para executar este projeto: utilizando o Visual Studio no Windows ou o Mono no Linux.

### 1. No Windows (Visual Studio)

1. Abra a solução `MeusContatos.sln` no **Visual Studio**.
2. Certifique-se de ter o banco de dados `AgendaDeContatos` configurado no seu SQL Server local (`localhost\SQLEXPRESS`).
3. Clique em **Iniciar** (F5) para compilar e executar o aplicativo.

### 2. No Linux (Usando Mono)

Este projeto pode ser compilado e executado no Linux utilizando o framework **Mono**.

**Passo 1**: Instale o Mono no seu sistema operacional (caso ainda não possua):
```bash
sudo apt install mono-complete
```

**Passo 2**: Compile a solução usando o `xbuild`:
```bash
xbuild MeusContatos/MeusContatos.sln
```

**Passo 3**: Execute o binário compilado usando o `mono`:
```bash
mono MeusContatos/MeusContatos/bin/Debug/MeusContatos.exe
```

---

## 🗄️ Banco de Dados

A string de conexão está configurada no `App.config`:
```xml
connectionString="Data Source=&quot;localhost \SQLEXPRESS&quot;;Initial Catalog=AgendaDeContatos;Integrated Security=True;Pooling=False"
```
Antes de executar, verifique se a base de dados está disponível na sua instância do SQL Server.
