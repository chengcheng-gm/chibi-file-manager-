![Janela inicial](print-inicial.png)

![Aplicativo aberto sem barras](print-aberto.png)

![canto inferior](inferior.png)

![Visão no navegador](navegador.png)

# NOTA EM PT-BR
# PROIBIDO O USO COMERCIAL 
# Antes de ler o projeto, por favor baixe ele através deste link: https://www.mediafire.com/file/1ueef9p2whkvpxt/AnimeFileManager.rar/file ou neste outro link: https://archive.org/download/anime-file-manager/AnimeFileManager.rar , pois não cabe aqui no Github. Tamanho aproximado de 1.000 MB (1GB). # 


# ENGLISH IMPORTANT NOTE
# COMMERCIAL USE PROHIBITED
# Before, please access the following link for the project files download: https://www.mediafire.com/file/1ueef9p2whkvpxt/AnimeFileManager.rar/file or this alternative one: https://archive.org/download/anime-file-manager/AnimeFileManager.rar , because exceeds the github file size limit. Project folder estimated size is 1.000 MB (1GB). # 

# 🌸 Chibi Repo Studio

Uma central de gerenciamento, organização e administração de repositórios GitHub, executada localmente no seu computador.

O **Chibi Repo Studio** é uma aplicação desenvolvida em Python com o objetivo de oferecer uma interface própria para administrar repositórios GitHub, facilitando operações que normalmente exigiriam navegar entre diferentes páginas da plataforma — unindo produtividade a um sistema de aparência customizável com mascote chibi animado (inspirado na estética de *Himouto! Umaru-chan* e personagens chibi estilo DDTank), cenários em SVG, efeitos visuais e áudio ambiente local.

---

## 🚀 Visão geral

O Chibi Repo Studio foi concebido para funcionar como um painel de controle pessoal para sua conta GitHub.

A aplicação utiliza a API oficial do GitHub para permitir o gerenciamento dos repositórios e seus conteúdos, oferecendo uma experiência centralizada, visualmente personalizável e simplificada.

---

## ✨ Principais funcionalidades

* **Gerenciamento de repositórios:**
  * Visualização e busca dos repositórios da conta.
  * Criação de novos repositórios (públicos ou privados).
  * Organização e acesso direto aos projetos.
  * Gerenciamento de *branches* e histórico de *commits*.
* **Gerenciamento de arquivos:**
  * Navegação pelo conteúdo e pastas dos repositórios.
  * Visualização e edição de arquivos no editor integrado.
  * Envio (*upload*) de arquivos individuais e conteúdos para os repositórios.
  * Exclusão de arquivos e envio de alterações com *commits*.
* **Mascote Chibi Interativo e Personalização Visual (`visual_admin.py`):**
  * Mascote chibi em SVG único (`chibi.svg` / `chibi-character.svg`) com múltiplas expressões (`base`, `alegre`, `braba`, `sonolenta`, `comilona` e `assustada`), animação de piscar e modo *peeker* interativo pelas bordas da tela.
  * Temas base (`sunset`, `night`, `matcha`) e cenários temáticos em SVG (`bg-rua.svg`, `bg-jardim.svg` e `bg-escola.svg`), além de efeitos em botões (`glow`, `lift`, `none`), vaga-lumes e trilha ambiente local via Web Audio API.
* **Ambiente local e acesso remoto opcional:**
  * Execução no próprio computador via Flask e Waitress, acessível pelo navegador ou em modo desktop.
  * Autenticação local para proteção do painel e integração opcional com Cloudflare Tunnel (`tunnel.py` / `cloudflared.exe`) para acesso externo.

---

## 🖥️ Tecnologias utilizadas

| Tecnologia | Finalidade |
| :--- | :--- |
| **Python** | Linguagem principal e scripts de automação/build |
| **Flask** | Aplicação web, API interna e rotas |
| **Waitress** | Servidor HTTP local |
| **GitHub REST API** | Comunicação e operações com o GitHub |
| **HTML / CSS / JavaScript / SVG** | Interface, animações do mascote e cenários visuais |
| **Cloudflare Tunnel** | Acesso remoto opcional |
| **Python Dotenv / JSON** | Gerenciamento de configurações e preferências visuais |

---

## 📂 Estrutura do projeto

```text
chibi-repo-studio/
│
├── app.py                      # Aplicação principal e rotas da API/interface
├── visual_admin.py             # Rotas de aparência, validação e geração de assets
├── instalar-personagem.py      # Instalador da personagem animada no template e static/
├── desktop.py                  # Inicialização em modo desktop
├── build_exe.py / gerar-exe.bat# Empacotamento em executável
├── run.py / iniciar.bat        # Scripts de inicialização local
├── tunnel.py / cloudflared.exe # Suporte a túnel externo
├── requirements.txt            # Dependências do projeto
│
├── assets/
│   ├── mascot/chibi.svg        # SVG fonte da personagem chibi
│   └── backgrounds/            # Fundos gerados/armazenados pelo visual_admin
│
├── templates/
│   └── index.html              # Interface principal do painel
│
├── static/
│   ├── app.css / app.js        # Estilos e lógica principal do painel
│   ├── chibi-animated.css      # Animações, expressões e posicionamento do mascote
│   ├── chibi-animated.js       # Controle de ciclo, expressões e interação do mascote
│   ├── chibi-character.svg     # SVG servido em /static/chibi-character.svg
│   ├── bg-rua.svg              # Cenário SVG: Rua Otaku / Noite Neon
│   ├── bg-jardim.svg           # Cenário SVG: Jardim da Himouto
│   └── bg-escola.svg           # Cenário SVG: Sala de Aula / Golden Hour
│
├── data/                       # Configurações locais (visual-settings.json)
└── README.md
⚙️ Requisitos
•	Windows, Linux ou outro sistema compatível com Python.
•	Python instalado.
•	Conexão com a internet.
•	Conta GitHub e Personal Access Token (PAT) com as permissões necessárias para as operações desejadas.
•	Para utilizar o acesso remoto opcional, configuração do Cloudflare Tunnel.
📥 Instalação e Como Usar
1.	Clonar o repositório:
Bash
git clone [https://github.com/chengcheng-gm/chibi-repo-studio.git](https://github.com/chengcheng-gm/chibi-repo-studio.git)
2.	Entrar na pasta do projeto:
Bash
cd chibi-repo-studio
3.	Criar um ambiente virtual:
Bash
python -m venv venv
4.	Ativar o ambiente virtual:
o	Windows:
Bash
venv\Scripts\activate
o	Linux:
Bash
source venv/bin/activate
5.	Instalar as dependências:
Bash
pip install -r requirements.txt
6.	Configurar o ambiente: Configure o arquivo .env (ou os arquivos de configuração disponíveis na versão instalada, como config.json / runtime_config.py). Exemplo das configurações gerais:
Code snippet
GITHUB_OWNER=seu-usuario
PORT=5000
ENABLE_TUNNEL=false
Segurança: nunca publique tokens de acesso, senhas ou credenciais pessoais no repositório.
7.	Preparar recursos visuais e personagem (caso necessário):
o	Para aplicar a personagem animada no templates/index.html e em static/chibi-character.svg:
Bash
python instalar-personagem.py
o	Certifique-se de que os SVGs de fundo (bg-rua.svg, bg-jardim.svg e bg-escola.svg) estejam presentes na pasta static/.
8.	Executar a aplicação: Inicie pelo ponto de entrada de sua preferência (python run.py, python desktop.py, iniciar.bat ou start.bat). Após iniciar o servidor, o painel local poderá ser acessado pelo navegador no endereço:
Plaintext
[http://127.0.0.1:5000](http://127.0.0.1:5000)
(Use Ctrl + F5 no navegador após alterar arquivos estáticos ou SVGs.)
🎨 Painel Admin · Aparência
Abra o modal ⚙ Admin na barra lateral para pré-visualizar e salvar suas preferências em data/visual-settings.json:
•	Fundo e tema: alterna entre os temas base (sunset, night, matcha) e os cenários temáticos em SVG (rua, jardim, escola).
•	Efeito dos botões: glow, lift ou none.
•	Vaga-lumes e personagem chibi: ativa ou desativa os elementos visuais e define o lado inicial da personagem (left ou right).
•	Música ambiente e volume: libera a reprodução de áudio no navegador e ajusta o volume da trilha local.
🔐 Segurança
O Chibi Repo Studio foi projetado para trabalhar com credenciais de acesso ao GitHub sem precisar incorporá-las diretamente ao código-fonte.
Recomendações:
•	Não compartilhe tokens pessoais.
•	Não publique arquivos .env, config.json com credenciais, backups (.bak) ou pastas locais (.venv, __pycache__).
•	Não envie credenciais para repositórios públicos.
•	Utilize somente as permissões necessárias para cada operação.
•	Proteja o acesso ao painel local.
•	Tenha cuidado ao habilitar o acesso remoto.
🌐 Cloudflare Tunnel
O projeto contempla integração opcional com Cloudflare Tunnel para possibilitar acesso remoto à aplicação fora da rede local, conforme a configuração do ambiente.
Por padrão, o acesso remoto pode permanecer desativado:
Code snippet
ENABLE_TUNNEL=false
Ative somente após configurar e testar corretamente o ambiente.
🛠️ Objetivos do projeto
O Chibi Repo Studio tem como objetivo evoluir para uma central completa de gerenciamento e personalização de projetos GitHub. Entre as áreas de evolução estão:
•	Interface administrativa aprimorada.
•	Melhor organização dos repositórios.
•	Gerenciamento avançado de arquivos e acompanhamento de operações.
•	Indicadores de progresso para transferências.
•	Ampliação de temas, cenários SVG e interações do mascote chibi.
•	Aprimoramento da integração com a API do GitHub.
📌 Status do projeto
Projeto em desenvolvimento. O Chibi Repo Studio está em evolução, com foco na ampliação de funcionalidades, melhoria da interface e aperfeiçoamento das operações de gerenciamento de repositórios. Algumas funcionalidades podem variar conforme a versão disponibilizada.
👨‍💻 Desenvolvedor
•	GitHub: @chengcheng-gm
•	Projeto: Chibi Repo Studio
📜 Licença
A licença do projeto deverá ser definida e publicada neste repositório.

