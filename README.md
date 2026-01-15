# 📊 Análise de Telefonia Móvel no Brasil — Dados da Anatel

## 📌 Contexto

A Agência Nacional de Telecomunicações (Anatel) divulga periodicamente dados públicos
sobre o mercado de telefonia móvel no Brasil.  
Este projeto utiliza esses dados para analisar a evolução do número de linhas móveis,
a adoção das tecnologias (2G, 3G e 4G) e a distribuição regional dos acessos,
buscando identificar padrões, tendências e possíveis desigualdades no acesso à
infraestrutura de telecomunicações.

## ❓ Perguntas de análise

A análise foi guiada pelas seguintes perguntas:

- Como evoluiu o número total de linhas móveis ao longo dos anos?
- Quais estados concentram a maior quantidade de acessos?
- Quais tecnologias estão em declínio e quais dominam o mercado?
- Existe desigualdade regional no acesso à telefonia móvel no Brasil?

## 🛠️ Tecnologias utilizadas

- Python  
- Pandas  
- Matplotlib  
- Jupyter Notebook  

## 🔍 Metodologia da análise

O processo de análise seguiu as seguintes etapas:

1. Importação dos dados públicos da Anatel a partir de arquivos CSV  
2. Inspeção inicial da base de dados (tipos de dados, valores nulos e estatísticas descritivas)  
3. Análise exploratória dos dados  
4. Agrupamentos por ano, estado (UF), DDD e tecnologia  
5. Visualização da evolução temporal dos acessos  
6. Interpretação dos resultados e extração de insights  

## 📈 Principais insights

- O número total de acessos cresce até aproximadamente 2016 e passa a apresentar queda nos anos seguintes.
- Tecnologias legadas (2G e 3G) mostram tendência de declínio ao longo do tempo.
- O 4G se consolida como a principal tecnologia de acesso móvel no Brasil.
- Estados da região Sudeste concentram a maior parte dos acessos.
- Estados da região Norte apresentam participação percentual muito inferior, evidenciando desigualdade regional.
- A pandemia (2020–2021) pode ter contribuído para a redução de linhas ativas, especialmente em planos pré-pagos.

## ▶️ Como executar o projeto

Clone o repositório:

```bash
git clone https://github.com/Johnny-Duart/Analise-Anatel.git
cd Analise-Anatel
Crie e ative um ambiente virtual:

python -m venv venv

# Windows
venv\Scripts\activate

# Linux / macOS
source venv/bin/activate
Instale as dependências:

pip install -r requirements.txt
Execute a análise:

Abra o Jupyter Notebook e rode as células do notebook localizado na pasta notebooks.

