📊 Projeto Node.js + Chart.js – Consulta de Dados e Geração de Gráficos 
Este projeto foi desenvolvidos em sala pelos alunos: Renan Humberto, Maria Gabriella, Italo Breno, Lucas Henrique, Hadassa, Heytor Pimentel, Rafaella Marques e Maria Livia. O projeto utiliza Node.js, node-fetch e chartjs-node-canvas para consultar dados de sensores em um canal público do ThingSpeak, processar os resultados e gerar gráficos de linha em formato PNG.

🚀 Funcionalidades

Consulta dados de sensores de um canal público do ThingSpeak.

Exibe no terminal informações da estação (nome, localização e sensores disponíveis).

Processa os valores recebidos e gera um gráfico de linha com os dados.

Salva o gráfico automaticamente como grafico.png.

📂 Estrutura do Projeto
📁 QueryData-thakingSpeak
 ┣ 📁 node_modules
 ┣ 📄 index.js          # Consulta e exibe metadados do canal
 ┣ 📄 graficos.js       # Gera gráfico PNG a partir dos dados do canal
 ┣ 📄 grafico.png       # Arquivo de saída (gráfico gerado)
 ┣ 📄 package.json      # Dependências e metadados do projeto
 ┣ 📄 package-lock.json # Controle das dependências
 ┗ 📄 README.md         # Documentação do projeto e apoio para rodar o projeto

⚙️ Instalação

Clone o repositório ou baixe os arquivos.
Instale as dependências com:
- npm install

Dependências utilizadas:
node-fetch
 → Faz requisições HTTP.
chartjs-node-canvas
 → Gera gráficos em imagem (PNG).

▶️ Uso
1. Exibir informações do canal

Execute:
node index.js

📌 Saída esperada (exemplo):

🛰️ Estação: Sensor IoT Teste
📍 Localização: -23.55, -46.63
📏 Sensores:
  field1: Temperatura
  field2: Umidade
  ...

2. Gerar gráfico de dados
Execute:
node graficos.js


📌 O script irá:

Buscar os dados por meio de um GET no field1 do canal público.

Gerar um gráfico de linha.

Salvar como grafico.png.

🛠️ Como funciona o código
index.js

Faz uma requisição HTTP ao canal do ThingSpeak.

Converte os dados em JSON.

Mostra no console:

Nome da estação.

Localização (latitude/longitude).

Sensores disponíveis (field1 até field8).

graficos.js

Faz a mesma requisição HTTP para obter os feeds.

Extrai os valores de field1 e suas datas (created_at).

Configura o gráfico de linha (usando Chart.js).

Exporta o gráfico em PNG e salva localmente.

📌 Observações

Atualmente o script usa apenas o field1 do canal.

É possível modificar o código para gerar gráficos de outros sensores (field2, field3, etc.).

O projeto foi testado em Node.js 18+.