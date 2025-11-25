# ReceitasDelícia - Sistema de Receitas Culinárias

Sistema web desenvolvido para compartilhamento de receitas culinárias, onde usuários podem cadastrar receitas, interagir com curtidas e comentários.

## Tecnologias Utilizadas

- **Frontend**: HTML5, CSS3, Bootstrap 5, JavaScript (Vanilla)
- **Backend**: Node.js, Express.js
- **Banco de Dados**: MySQL
- **Fonte**: Inter (Google Fonts)

## Estrutura do Projeto

```
project/
├── backend/
│   ├── server.js          # Servidor Express
│   ├── package.json       # Dependências do backend
│   └── test-db.js         # Script de teste do banco de dados
├── frontend/
│   ├── index.html         # Página principal
│   ├── styles.css         # Estilos customizados
│   ├── app.js             # Lógica JavaScript
│   └── anexos/            # Recursos (ícones, imagens, CSVs)
│       ├── icones/        # Ícones SVG
│       ├── imagens_perfil/# Fotos de perfil dos usuários
│       ├── logo_saepsaude/# Logo da empresa
│       └── arquivos_CSV/  # Arquivos CSV de dados
├── database.sql           # Script de criação do banco
├── import_csv.sql         # Script para importar dados do CSV
├── update_database.sql    # Script de atualização do banco
├── fix_utf8.sql          # Script para corrigir encoding UTF-8
├── fix_utf8.sh           # Script para aplicar correção UTF-8
├── docker-compose.yml     # Configuração Docker para MySQL
├── start.sh              # Script de inicialização rápida
└── README.md             # Este arquivo
```

## Instalação e Configuração

### 1. Banco de Dados com Docker (Recomendado)

A forma mais fácil de configurar o MySQL é usando Docker:

```bash
# Iniciar o container MySQL
docker-compose up -d

# Verificar se está rodando
docker-compose ps

# Ver logs
docker-compose logs -f mysql
```

O Docker irá:
- Criar o container MySQL na porta 3306
- Criar automaticamente o banco de dados `receitasdelicia`
- Executar o script `database.sql` automaticamente
- Configurar usuário e senha

**Credenciais padrão do Docker:**
- Host: `localhost`
- Porta: `3306`
- Usuário root: `root` / Senha: `rootpassword`
- Usuário: `receitasuser` / Senha: `receitaspass`
- Database: `receitasdelicia`

**Para parar o container:**
```bash
docker-compose down
```

**Para parar e remover os dados:**
```bash
docker-compose down -v
```

### 1.1. Banco de Dados Manual (Sem Docker)

Se preferir instalar o MySQL manualmente:

Execute o script SQL para criar o banco de dados:

```bash
mysql -u root -p < database.sql
```

Ou importe manualmente o arquivo `database.sql` no seu MySQL.

### 2. Backend

```bash
cd backend
npm install
```

Crie um arquivo `.env` na pasta `backend` com as seguintes variáveis:

**Se estiver usando Docker:**
```
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=rootpassword
DB_NAME=receitasdelicia
PORT=3000
```

**Se estiver usando MySQL manual:**
```
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=sua_senha
DB_NAME=receitasdelicia
PORT=3000
```

Você pode copiar o arquivo `.env.example` para `.env` e ajustar as credenciais:
```bash
cd backend
cp .env.example .env
# Edite o arquivo .env com suas credenciais
```

Inicie o servidor:

```bash
npm start
# ou para desenvolvimento com nodemon
npm run dev
```

O servidor estará rodando em `http://localhost:3000`

### 3. Corrigir Encoding UTF-8 (Se necessário)

Se você encontrar problemas com caracteres especiais (ex: "ReceitasDelÃ­cia" ao invés de "ReceitasDelícia"), execute o script de correção:

**Com Docker:**
```bash
./fix_utf8.sh
```

**Manual:**
```bash
# Conecte ao MySQL e execute:
mysql -uroot -prootpassword receitasdelicia < fix_utf8.sql
```

Isso irá:
- Converter todas as tabelas para UTF-8 (utf8mb4)
- Corrigir o encoding de todas as colunas de texto
- Atualizar os dados existentes com encoding correto

**Nota:** Se você está criando o banco pela primeira vez, o `database.sql` já está configurado com UTF-8. Este script é apenas para corrigir bancos existentes.

### 4. Frontend

O frontend pode ser servido de duas formas:

**Opção 1: Servidor HTTP simples (Python)**
```bash
cd frontend
python3 -m http.server 8000
```

**Opção 2: Servidor HTTP simples (Node.js)**
```bash
cd frontend
npx http-server -p 8000
```

Acesse `http://localhost:8000` no navegador.

**Nota**: 
- Se usar um servidor diferente, ajuste a variável `API_URL` no arquivo `app.js` (linha 1).
- Certifique-se de que o backend está rodando na porta 3000 antes de acessar o frontend.

## Arquivos de Imagem e Recursos

Os arquivos necessários já estão incluídos na pasta `frontend/anexos/`:

### Ícones (`frontend/anexos/icones/`)
- `coracao.svg` - Ícone de curtida
- `CoracaoVermelho.svg` - Ícone de coração vermelho (quando curtido)
- `comentario.svg` - Ícone de comentário
- `send.svg` - Ícone de enviar
- `instagram.svg` - Ícone do Instagram
- `twitter.svg` - Ícone do Twitter
- `tiktok.svg` - Ícone do TikTok
- `progresso.svg` - Ícone de progresso/atividades

### Imagens (`frontend/anexos/`)
- `logo_saepsaude/SAEPSaude.png` - Logo da empresa
- `imagens_perfil/usuario01.jpg` - Foto de perfil do usuário 1
- `imagens_perfil/usuario02.jpg` - Foto de perfil do usuário 2
- `imagens_perfil/usuario03.jpg` - Foto de perfil do usuário 3

### Dados CSV (`frontend/anexos/arquivos_CSV/`)
- `usuario.csv` - Dados dos usuários
- `atividade.csv` - Dados de atividades (referência)

## Usuários de Teste

O banco de dados já vem com usuários de exemplo baseados no CSV fornecido. Para fazer login, use:

- **Email**: `saepsaude@email.com` | **Senha**: `123456` (Usuário: saepsaude)
- **Email**: `usuario1@email.com` | **Senha**: `123456` (Usuário: usuario1)
- **Email**: `usuario2@email.com` | **Senha**: `123456` (Usuário: usuario2)
- **Email**: `usuario3@email.com` | **Senha**: `123456` (Usuário: usuario3)

**Nota**: Todos os usuários de teste usam a mesma senha `123456` para facilitar os testes.

## Funcionalidades Implementadas

### ✅ Requisitos Atendidos

1. **Componente Perfil**
   - Logo e nome da empresa carregados do banco
   - Total de receitas
   - Total de pontos de dificuldade
   - Botão "Receitas" (desabilitado para não logados)
   - Rodapé com redes sociais

2. **Componente Principal**
   - Botão de login/logout
   - Filtros por tipo (Sobremesa, Prato Principal, Aperitivo)
   - Listagem de receitas com paginação (4 por página)
   - Informações: título, foto do usuário, nome, tempo, porções, dificuldade, data
   - Sistema de likes (curtir/descurtir)
   - Sistema de comentários
   - Modal de login

3. **Cadastro de Receitas**
   - Formulário completo com validações
   - Campos obrigatórios destacados em vermelho
   - Tipos: Sobremesa, Prato Principal, Aperitivo
   - Tempo de preparo (minutos)
   - Porções (número)
   - Dificuldade: Fácil, Médio, Difícil

4. **Interações**
   - Likes incrementam/decrementam
   - Comentários com validação (mínimo 3 caracteres)
   - Filtros funcionam apenas para usuários logados
   - Paginação completa (Primeira, Anterior, Próxima, Última)

5. **Autenticação**
   - Login/Logout
   - Proteção de rotas
   - Modal de login quando necessário

## Cores Utilizadas

- `#FFFFFF` - Branco
- `#000000` - Preto
- `#333333` - Cinza escuro
- `#483DAD` - Roxo (ativo/selecionado)
- `#FF0000` - Vermelho (like ativo)

## Observações

- O sistema é uma SPA (Single Page Application)
- Todas as interações são dinâmicas sem recarregar a página
- O backend usa autenticação simples via header `user-id`
- Para produção, implemente JWT ou sessões mais seguras
- As senhas estão em texto simples para facilitar testes (use bcrypt em produção)

