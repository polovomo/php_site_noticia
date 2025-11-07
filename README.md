## 🎯 Objetivo
Modularizar o código PHP através da inclusão de arquivos externos, promovendo **organização**, **reutilização de código** e **manutenção facilitada**.

---

## 🔍 Diferenças entre `include` e `require`

A principal distinção entre `include` e `require` está em **como tratam erros**:

| Função | Comportamento ao não encontrar o arquivo | Tipo de erro | Execução do script |
|---------|------------------------------------------|---------------|--------------------|
| `include` | Exibe um aviso (E_WARNING) | Não fatal | Continua |
| `require` | Lança erro fatal (E_COMPILE_ERROR) | Fatal | Interrompe |

### 🧠 Quando usar cada um:
- ✅ **`include`** → para partes **opcionais**, como um rodapé ou um bloco de anúncios.  
- ✅ **`require`** → para partes **essenciais**, como a **conexão com o banco de dados** ou **funções globais**.

---

## ♻️ Variações Importantes

Para evitar incluir o mesmo arquivo mais de uma vez (o que pode gerar erros de redefinição de funções ou classes), o PHP oferece:

| Função | Características |
|--------|-----------------|
| `include_once` | Igual ao `include`, mas evita duplicações. |
| `require_once` | Igual ao `require`, mas garante inclusão única. |

💡 **Dica:** Use `require_once` em arquivos críticos (ex: `config/conexao.php`).

---

## 📁 Estrutura de Arquivos do Projeto

/projeto
│-- /templates
│ │-- cabecalho.php
│ │-- rodape.php
│
│-- /config
│ │-- conexao.php
│
│-- index.php
│-- sobre.php
│-- style.css

pgsql
Copiar código

---

## 🗄️ Banco de Dados (Pré-requisito)

Antes de executar o projeto, crie o banco e a tabela executando o script abaixo no **phpMyAdmin** ou no **MySQL**:

```sql
-- 1. Cria o banco de dados
CREATE DATABASE IF NOT EXISTS meu_banco
DEFAULT CHARACTER SET utf8mb4
DEFAULT COLLATE utf8mb4_general_ci;

-- 2. Seleciona o banco
USE meu_banco;

-- 3. Cria a tabela
CREATE TABLE IF NOT EXISTS noticias (
    id INT AUTO_INCREMENT PRIMARY KEY,
    titulo VARCHAR(255) NOT NULL,
    conteudo TEXT,
    data_publicacao TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 4. Insere alguns registros
INSERT INTO noticias (titulo, conteudo) VALUES
('PHP: A Escolha Certa para Web', 'Conteúdo da primeira notícia...'),
('Entendendo include vs. require', 'Conteúdo da segunda notícia...'),
('Hackathon da Escola Técnica', 'As inscrições estão abertas!');
🎨 Estilização (style.css)
O arquivo style.css define o layout básico e um design moderno para os cards de notícias.

css
Copiar código
/* Reset e fontes */
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
    background-color: #f4f4f4;
    color: #333;
    line-height: 1.6;
}

/* Cabeçalho */
header {
    background-color: #004a91;
    color: #ffffff;
    padding: 20px 0;
    text-align: center;
    border-bottom: 4px solid #002d57;
}
nav a:hover { background-color: #006bc2; }

/* Conteúdo principal */
main {
    width: 80%;
    max-width: 960px;
    margin: 30px auto;
    padding: 25px;
    background-color: #ffffff;
    border-radius: 8px;
}

/* Cards de notícias */
.noticias-container {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
}

.card {
    flex-basis: calc(50% - 10px);
    border: 1px solid #ddd;
    border-radius: 8px;
    box-shadow: 0 2px 5px rgba(0,0,0,0.05);
    margin-bottom: 20px;
    background: #fff;
}
🧱 Exemplo 1 — Reutilizando Componentes com include
/templates/cabecalho.php
php
Copiar código
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <title>Meu Site Dinâmico</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>Bem-vindo ao Meu Site</h1>
        <nav>
            <a href="index.php">Início</a>
            <a href="sobre.php">Sobre</a>
        </nav>
    </header>
    <main>
/templates/rodape.php
php
Copiar código
    </main>
    <footer>
        <p>&copy; <?php echo date("Y"); ?> Meu Site. Todos os direitos reservados.</p>
    </footer>
</body>
</html>
/index.php
php
Copiar código
<?php include 'templates/cabecalho.php'; ?>

<h2>Página Inicial</h2>
<p>Este é o conteúdo principal da página inicial.</p>

<?php include 'templates/rodape.php'; ?>
🧩 Exemplo 2 — Conexão com Banco de Dados usando require_once
/config/conexao.php
php
Copiar código
<?php
$servidor = "localhost";
$usuario = "root";
$senha = "";
$banco = "meu_banco";

$conexao = new mysqli($servidor, $usuario, $senha, $banco);

if ($conexao->connect_error) {
    die("Falha na conexão: " . $conexao->connect_error);
}

$conexao->set_charset("utf8");
?>
/index.php (versão com banco de dados)
php
Copiar código
<?php
require_once 'config/conexao.php';
include 'templates/cabecalho.php';
?>

<h2>Últimas Notícias</h2>
<p>Veja o que há de novo em nossa plataforma e no mundo da tecnologia.</p>

<div class="noticias-container">
    <?php
    $sql = "SELECT titulo, conteudo, data_publicacao 
            FROM noticias 
            ORDER BY data_publicacao DESC 
            LIMIT 6";
    $resultado = $conexao->query($sql);

    if ($resultado && $resultado->num_rows > 0) {
        while ($noticia = $resultado->fetch_assoc()) {
            $data = new DateTime($noticia['data_publicacao']);
            $data_formatada = $data->format('d/m/Y H:i');
            $conteudo_curto = mb_substr($noticia['conteudo'], 0, 150);
            if (mb_strlen($noticia['conteudo']) > 150) {
                $conteudo_curto .= "...";
            }

            echo '<article class="card">';
            echo '  <div class="card-conteudo">';
            echo '      <h3>' . htmlspecialchars($noticia['titulo']) . '</h3>';
            echo '      <p>' . htmlspecialchars($conteudo_curto) . '</p>';
            echo '  </div>';
            echo '  <div class="card-meta">';
            echo '      Publicado em: ' . $data_formatada;
            echo '  </div>';
            echo '</article>';
        }
    } else {
        echo "<p>Nenhuma notícia encontrada no banco de dados.</p>";
    }

    $conexao->close();
    ?>
</div>

<?php include 'templates/rodape.php'; ?>
