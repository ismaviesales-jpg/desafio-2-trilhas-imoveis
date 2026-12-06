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
