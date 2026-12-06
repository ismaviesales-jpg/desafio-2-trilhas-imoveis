# desafio-2-trilhas-imoveis
# Análise de Imóveis para Aluguel em São Luís - MA (Desafio 2 - Trilhas)

## 1. Sobre a Base de Dados
A base utilizada contém informações de *320 anúncios únicos de imóveis para aluguel* (após remoção de 8 duplicatas da base original de 328 registros) distribuídos em 8 bairros de São Luís - MA (Ponta d'Areia, Calhau, Renascença, Cohama, Cohab, Turu, Anil e Centro).

> *Nota:* A base original sem alterações está preservada na pasta dados/ conforme solicitado nas regras do desafio.

### Dicionário de Variáveis (Colunas)
* *id_anuncio*: Identificador numérico único de cada anúncio.
* *bairro*: Bairro onde o imóvel está localizado.
* *tipo*: Categoria do imóvel (Apartamento, Casa ou Kitnet).
* *quartos*: Quantidade de dormitórios do imóvel (1 a 4 quartos).
* *area_m2*: Área total do imóvel em metros quadrados (m²).
* *mobiliado*: Indica se o imóvel já vem mobiliado (Sim ou Não).
* *aceita_pet*: Indica se o imóvel permite animais de estimação (Sim ou Não).
* *aluguel*: Valor mensal do aluguel em reais (R$).
* *condominio*: Valor mensal da taxa de condomínio em reais (R$).

---

## 2. Perguntas de Investigação da Equipe
1. *Diferença de preço entre bairros:* Quais bairros concentram os maiores e menores valores medianos de aluguel e custo total (aluguel + condomínio)?
2. *Impacto do tamanho e tipo no valor:* Como o tipo de imóvel (Apartamento, Casa, Kitnet) e a área (area_m2) influenciam o valor do aluguel por metro quadrado?
3. *Comparação entre dois grupos (Teste de Hipótese):* Imóveis mobiliados (Sim) possuem valor médio/mediano de aluguel significativamente maior do que imóveis não mobiliados (Não)?

## CONCLUSÕES

A análise dos 320 anúncios de imóveis para aluguel em São Luís – MA permitiu responder às perguntas propostas pela equipe e mostrou que o valor do aluguel depende de vários fatores, principalmente da localização.

### 1. Diferença de preço entre bairros

Ponta d'Areia apresentou o maior aluguel mediano, seguida por Calhau e Renascença, que formam o grupo de bairros mais caros. Cohama ficou em posição intermediária, enquanto Cohab, Turu, Anil e Centro concentraram os menores valores, sendo o Centro o bairro mais barato.

Ao incluir o condomínio no cálculo do custo total, Ponta d'Areia manteve a liderança, com custo total mediano de R$ 3.500,00, enquanto o Centro permaneceu com o menor valor, de R$ 1.520,00. O topo e a base do ranking não mudaram. Apenas Cohab, Turu e Anil trocaram de posição entre si, apresentando valores próximos.

### 2. Impacto do tamanho e do tipo de imóvel no valor

A área apresentou uma correlação positiva moderada a forte com o valor do aluguel, com coeficiente de Pearson de 0,621. Isso indica que imóveis maiores tendem a apresentar aluguéis mais elevados. Entretanto, a correlação não implica causalidade, pois outros fatores, como localização e tipo do imóvel, também influenciam os preços.

Em relação ao valor por metro quadrado, as kitnets apresentaram a maior média, de R$ 36,24/m², seguidas pelas casas, com R$ 30,53/m², e pelos apartamentos, com R$ 29,19/m². Portanto, embora tenham menor valor de aluguel total, as kitnets apresentam um custo proporcionalmente maior em relação à área oferecida.

### 3. Comparação entre imóveis mobiliados e não mobiliados

Os imóveis mobiliados apresentaram aluguel médio de R$ 2.479,67, enquanto os não mobiliados tiveram média de R$ 1.941,35, uma diferença de aproximadamente R$ 538,32.

Os testes t de Welch e Mann-Whitney apresentaram valor-p de aproximadamente 0,0008, inferior ao nível de significância de 0,05. Dessa forma, rejeitou-se a hipótese nula, encontrando evidências de diferença estatisticamente significativa entre os grupos. Os resultados indicam que os imóveis mobiliados tendem a apresentar valores de aluguel mais elevados.

### Consideração final

De modo geral, a análise mostrou que a localização, a área, o tipo de imóvel e a condição de mobília estão associados aos valores de aluguel. Os resultados permitiram compreender melhor as diferenças de preços entre os bairros e as características dos imóveis disponíveis para locação em São Luís – MA.

---

## INTEGRANTES DA EQUIPE

- **Ismael Viégas:** definição das perguntas e preparação dos dados (seções 1, 2 e 3).
- **Danilo José:** análise, estatísticas descritivas e visualizações (seções 4 e 5).
- **Davi Esdras:** teste de hipótese, conclusões e reflexão (seções 6, 7 e 8).
