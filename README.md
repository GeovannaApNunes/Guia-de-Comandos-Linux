# 🐧 Comandos Linux Essenciais

Este repositório reúne os principais comandos do Linux, divididos por categorias, com explicações simples e exemplos práticos. Ideal para consulta rápida!

---

## 📌 Índice

- [Comandos Básicos](#comandos-básicos)
- [Navegação em Diretórios](#navegação-em-diretórios)
- [Manipulação de Arquivos](#manipulação-de-arquivos)
- [Permissões e Usuários](#permissões-e-usuários)
- [Gerenciamento de Processos](#gerenciamento-de-processos)
- [Rede](#rede)
- [Gerenciadores de Pacotes](#gerenciadores-de-pacotes)
- [Scripts Bash (Exemplo)](#scripts-bash-exemplo)

---
<div align="center">
  
## 📦 Comandos Básicos

| Comando        | Descrição                         |
|----------------|-----------------------------------|
| `pwd`          | Mostra o diretório atual          |
| `clear`        | Limpa a tela do terminal          |
| `history`      | Exibe histórico de comandos       |
| `echo`         | Mostra uma mensagem               |
| `man comando`  | Exibe o manual do comando         |
| `exit`         | Encerra o terminal                |



## 📁 Navegação em Diretórios

| Comando    | Descrição                            |
|------------|----------------------------------------|
| `cd`       | Muda de diretório                     |
| `ls`       | Lista arquivos e pastas               |
| `ls -la`   | Lista com detalhes e arquivos ocultos |
| `tree`     | Mostra a estrutura de diretórios      |
| `..`       | Diretório anterior                    |



## 🧾 Manipulação de Arquivos

| Comando               | Descrição                          |
|------------------------|--------------------------------------|
| `touch arquivo.txt`   | Cria um novo arquivo                |
| `mkdir pasta`         | Cria uma nova pasta                 |
| `rm arquivo`          | Remove arquivo                      |
| `rm -r pasta`         | Remove pasta recursivamente         |
| `cp origem destino`   | Copia arquivos ou pastas            |
| `mv origem destino`   | Move ou renomeia arquivos ou pastas |



## 🔐 Permissões e Usuários

| Comando                         | Descrição                                |
|----------------------------------|--------------------------------------------|
| `chmod +x arquivo.sh`           | Dá permissão de execução                  |
| `chmod 755 arquivo.sh`          | Permissão personalizada                   |
| `chown usuario:grupo arquivo`   | Muda o dono de um arquivo                 |
| `adduser nome`                  | Cria um novo usuário                      |
| `passwd nome`                   | Altera a senha de um usuário              |



## ⚙️ Gerenciamento de Processos

| Comando      | Descrição                                |
|--------------|--------------------------------------------|
| `ps aux`     | Lista todos os processos ativos            |
| `top`        | Exibe processos em tempo real              |
| `htop`       | Versão interativa do top (instalar antes) |
| `kill PID`   | Encerra um processo pelo PID               |
| `jobs`       | Mostra tarefas em segundo plano            |
| `fg %n`      | Traz tarefa ao primeiro plano              |
| `bg %n`      | Coloca tarefa em segundo plano             |



## 🌐 Rede

| Comando          | Descrição                            |
|------------------|----------------------------------------|
| `ip a`           | Mostra interfaces de rede             |
| `ifconfig`       | Mostra configurações de rede (legacy) |
| `ping endereço`  | Testa a conexão com um host           |
| `curl`           | Faz requisições HTTP                  |
| `wget`           | Baixa arquivos da internet            |
| `netstat -tuln`  | Mostra portas abertas                 |
| `ss -tuln`       | Alternativa moderna ao netstat        |

</div>

## 📦 Gerenciadores de Pacotes

### APT (Debian/Ubuntu)

```bash
sudo apt update
sudo apt upgrade
sudo apt install nome-do-pacote
```

### DNF (Fedora/CentOS/RHEL)

```bash
sudo dnf update
sudo dnf install nome-do-pacote
```

### Snap

```bash
sudo snap install nome-do-app --classic
```

### Flatpak

```bash
flatpak install flathub org.nome.App
```

---

## 🖥️ Scripts Bash (Exemplo)

```bash
#!/bin/bash

echo "Qual seu nome?"
read nome
echo "Olá, $nome! Seja bem-vindo(a) ao Linux!"
```

### Executar o script:

```bash
chmod +x ola.sh
./ola.sh
```

---

## ✨ Obrigado por visitar!

Se você achou este material útil, ⭐ marque este repositório ou compartilhe com alguém que está aprendendo Linux!  
Contribuições são sempre bem-vindas. 🚀

Feito com 💻 por [Geovanna Nunes](https://www.linkedin.com/in/geovanna-nunes/)
