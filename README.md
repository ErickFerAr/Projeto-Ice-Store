🎮 Projeto Ice Store: Análise de Vendas Globais de Jogos de Videogame
📋 Visão Geral do Projeto
Este projeto consiste em uma análise exploratória de dados e testes estatísticos sobre o mercado global de jogos de videogame, utilizando dados de vendas de diferentes plataformas, gêneros e regiões. O objetivo é identificar tendências de mercado, determinar as plataformas e gêneros mais lucrativos, e analisar a influência das avaliações de críticos e usuários nas vendas.

🎯 Objetivo
Analisar o histórico de vendas de jogos de videogame até 2016 para:

Entender a dinâmica de lançamentos ao longo dos anos.

Identificar as plataformas mais populares e lucrativas, com foco nos últimos 10 anos do dataset.

Determinar os gêneros de jogos com maior volume de vendas em diferentes regiões (América do Norte, Europa e Japão).

Avaliar a correlação entre as vendas e as avaliações de críticos e usuários.

Analisar a distribuição de vendas com base na classificação etária (ESRB).

💾 Fonte de Dados
O projeto utiliza o arquivo games.csv, que contém dados detalhados sobre jogos, incluindo:

Nome do jogo

Plataforma

Ano de lançamento

Gênero

Vendas por região (NA, EU, JP, Other - em milhões)

Nota dos Críticos (Critic_Score)

Nota dos Usuários (User_Score)

Classificação ESRB (Rating)

🛠️ Tecnologias e Bibliotecas
O projeto foi desenvolvido em um Jupyter Notebook e utilizou as seguintes bibliotecas Python:

pandas e numpy: Para manipulação e tratamento de dados.

matplotlib.pyplot e seaborn: Para visualização e criação de gráficos.

scipy.stats (especificamente ttest_ind): Para a realização de testes estatísticos de hipóteses.

⚙️ Etapas do Projeto
O desenvolvimento seguiu as seguintes etapas principais:

1. Pré-processamento e Limpeza de Dados
Ajuste de Colunas: Conversão dos nomes das colunas para minúsculas.

Tratamento de Valores Ausentes:

Valores ausentes em Name e Genre foram preenchidos com 'Unknown'.

A coluna Year_of_Release foi convertida para tipo inteiro, preenchendo ausentes com 0.

Padronização e Preenchimento de Notas:

Valores 'tbd' (To Be Determined) em User_Score foram tratados como ausentes (NaN).

As colunas Critic_Score e User_Score foram padronizadas para a mesma escala (0 a 100), sendo preenchidas com suas respectivas médias.

Criação de Nova Coluna: Adição da coluna total_sales (soma das vendas regionais) para análise de lucratividade.

2. Análise Exploratória e Testes Estatísticos
Análise da distribuição de jogos lançados por ano.

Identificação das plataformas com maior volume de vendas globais e regionais nos últimos 10 anos.

Cálculo da correlação entre as avaliações e as vendas.

Análise da preferência de gêneros e classificações etárias por região.

Realização de testes de hipóteses para verificar diferenças estatísticas entre as notas de usuários e entre as vendas de diferentes gêneros/plataformas.

💡 Principais Conclusões
A análise resultou nos seguintes insights importantes para o mercado:

Foco no Período Recente: A maioria dos jogos foi lançada nos últimos 10 anos do dataset.

Longevidade da Plataforma: Plataformas de sucesso, como PS3, X360 e Wii, demonstraram ter uma "vida útil" de cerca de 10 anos antes de darem lugar à próxima geração.

Gêneros Mais Lucrativos: Os gêneros Ação, Shooter e Esportes são os mais lucrativos em todas as regiões, com o gênero Role-Playing sendo particularmente forte no Japão.

Influência das Avaliações: As avaliações de críticos profissionais apresentaram uma leve correlação com o número de vendas, sugerindo que os consumidores as consideram. Por outro lado, as avaliações de usuários não tiveram um impacto significativo.

Diferença Estatística de Notas: Foi concluído, através de testes estatísticos, que há uma diferença significativa nas notas de usuários entre os jogos de Xbox One e PC.