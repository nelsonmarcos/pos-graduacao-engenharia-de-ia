1. Definição do problema

Uma fintech de 1000 funcionários e 100 mil clientes tem percebido um aumento de gastos com tarifas de suporte estendido da AWS. Essa tarifa é uma cobrança feita pela AWS para clientes que executam versões de serviços que não possuem suporte oficial da comunidade/empresas que os desenvolvem.

Situação atual:

O gasto anual estimado com tarifas de suporte estendido atualmente é de $127.000,00. O acompanhamento dessas tarifas é totalmente manual e reativo. Não há nenhuma atuação que verifique quais sistemas se aproximam do período final de suporte e nem dos sistemas que já estão em suporte estendido.

Esse cenário possui as seguintes características:

* A AWS oferece uma API com os ciclos de suporte de seus produtos
* Entretanto a API informa para alguns serviços, para outros serviços a informação é disponibilizada através de páginas web que não possuem uma ou estrutura fixa
* A AWS tipicamente avisa mudanças no ciclo de suporte com um período de 12 meses de antecedência e que atualmente existem 9 calendários de suporte estendido. 

Nesse cenário, criar um sistema automatizado para gestão de ciclo de suporte requer a habilidade de lidar com dados estruturados e não estruturados.

Objetivo do negócio

Mapear de forma programática o ciclo de suporte de todos os serviços da AWS que possuem suporte estentido, afim de notificar gerentes e diretores o cenário atual, com o intuito evitar que essa tarifca incorra desnecessariamente.


2. Natureza do problema

Categoria|Avaliação
|---|---|
Derterminístico|Parcialmente
Previsão(ML) | Não
Linguagem / Interpretação|Parcialmente
Autonomia / Agente | Não

Análise:

Conformes descrito anteriormente, alguns serviços possuem APIs que informam o período de suporte e o início de tarifas de suporte estendido. Para os serviços que cujas APIs informam as datas dos ciclos de suporte, o desenvolvimento de uma solução determinística atende os requisitos. Entretanto para os serviços que não possuem essa API, a solução determinística é mais frágil pois precisa ler conteúdo de páginas web que não possuem contratos e estrutura confiável.

Categoria predominante:

Linguagem + interpretação semântica

3. Comparação entre alternativas

Alternativa A - Sistema beaseado em regras

Abordagem

Obter as datas de ciclo de vida da API e realizando parse de texto nas páginas web com as informações.

Vantagens

* Previsibilidade
* Controle

Desvantagens / Riscos

* Frágilidade em caso de mudanças nas páginas web

Baixo custo de desenvolvimento e baixo custo operacional

Alternativa B - Machine Learning

Abordagem

Scrapping de páginas de suporte da AWS e treinamento de um modelo para extração de entidades como nome de serviço, versão e datas de suporte.

Capacidade de identificar e classificar informações em documentos com estruturas variadas, desde que existam dados de treinamento representativos.

Vantagens
* Capacidade de mapeamento de informações em caso de variações das fontes de informações (desde que existam dados suficientes para treinamento do modelo_

Desvantagens
* Complexidade
* Confiabilidade limitada

Alto custo de desenvolvimento e baixo custo operacional

Alternativa C - Solução por LLM

Abordagem

Consultas diretas ao modelo para obter o ciclo de suporte dos produtos.

Vantagens
* Facilidade de uso

Desvantagens
* Risco de informações inconsistentes
* Risco de alucinação

Baixo custo de desenvolvimento e baixo custo operacional

Alternativa D - Solução híbrida

Abordagem

Obter através da API os ciclos de suporte que estejam disponíveis e utilizar LLM para leitura e navageção  das páginas web da documentação de serviços que não possuam APIs. Em seguida soilicitar a validação dos dados obtivos por um  humano.

Uma vez criada a estrutura de dados com todos os ciclos de suporte, é possível criar uma automação que verifique a versão de cada serviço e notifique o seu responsável de acordo com a proximidade do fim do suporte padrão.

Baixo custo de desenvolvimento e baixo custo operacional

4. Matriz comparativa de soluções

Critério|Regras|ML|LLM|Híbrida
|---|---|---|---|---
Custo de implantação|baixo|médio|médio|baixo
Custo Operacional|baixo|baixo|baixo|baixo
Templo de implemenetação|baixo|baixo|baixo|baixo|
Risco de erro| medio|medio|medio|baixo
Facilidade de manutenção|media|media|media|alta
Escalabilidade|alta|alta|alta|alta
Governança|alta|media|media|alta

Informações adicionais

Custo de implementação: para esse cenário foi considerado o volume de dados e o tamanho do projeto

Custo Operacional: por ser uma operação de baixo risco, não há necessidade de alto investimento em operacional
Tempo de implementação: consideramos baixo um tempo inferior a 1 mês de trabalho

5. Recomendação

Para o cenário atual, recomendamos a solução híbrida.

Essa solução aproveita ferramentas mais robustas (APIs) e oferece facilidade para o desafio da leitura semântica de páginas web. Por último, a validação humana na última etapa, garante que o comportamento probabilístico da LLM gere inconsistência no sistema.

Estima-se um custo de desenvolvimento em torno de $10.000,00 e custo anual de manutenção e operação em torno de $3.000,00.

6. Limitações

Em cenários onde houverem grandes reestruturações da documentação da AWS, é possível que as LLMs possam não encontrar as informações demandadas. Para esses cenários, precisamos que as LLMs sejam explícitas em seus resultados, deixando claro quando a informação buscada não for encontada.

7. Mapa de riscos

Risco|Impacto|Mitigação
|---|---|---|
Base de dados desatualizada|Alto|Atualização programada e alertas de falha
Alucinação do modelo|Alto|Validação humana na última etapa
Crestimento de custo|Baixo|Alertas de custos da automação
Serviços não mapeados|Médio|Acompanhamento humano

8. Conclusão

A solução recomendada faz o uso de programação detereminística nos cenários em que ela é capaz de atender a demanda com 100% de segurança e deixa a cargo de uma LLM os cenários complexos.

A solução possui um baixo custo pois a frequência de atualização dos dados pode ser realizada de forma mensal.
