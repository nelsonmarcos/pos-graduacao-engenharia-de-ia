1 - Definição do problema

Uma fintech de 1000 funcionários e 100 mil clientes tem percebido um aumento de gastos com serviços de suporte estendido da AWS. Esse serviço é uma cobrança feita pela AWS para clientes que executem versões de serviços que não possuem suporte oficial dos seus desenvolvedores.

Situação atual:

O controle com os gastos é totalmente reativo. Não há um local centralizado com o inventário dos bancos de dados 

Embora a AWS forneça uma API com o ciclo de suporte de alguns serviços, para outros serviços a informação é disponibilizada através de páginas web que não possuem uma ou estrutura fixa.

Objetivo do negócio

Mapear de forma programática o ciclo de suporte de todos os bancos de dados da AWS afim de notificar gerentes e diretores o cenário atual, com o intuito evitar que instâncias de bancos de dados entrem em cobrança de suporte estendido.


2 - Natureza do problema

Categoria|Avaliação
Derterminístico|Parciamentle
Previsão(ML) | Não
Linguagem / Interpretação|Parcialmente
Autonomia / Agente | Não

Análise:

Para os serviços que possuem APIs que informam as datas dos ciclos de suporte, o desenvolvimento de uma solução determinística funcionaria muito bem. Entretanto para os serviços que não possuem essa API, a solução determinística é mais frágil pois está sujeita a conteúdo de páginas web que não possuem contratos e estrutura confiável.

Categoria predominante:

Linguagem + interpretação semântica

3. Comparação entre alternativas

Alternativa A - Sistema beaseado em regras

Abordagem

Obter as datas de ciclo de vida da API e realizando parse de texto nas páginas web com as informações.

Vantagens

Previsibilidade
Controle

Desvantagens / Riscos

Frágilidade em caso de mudanças nas páginas web

Alternativa B - Machine Learning

Abordagem

Treinar um modelo para prever o ciclo de suporte dos serviços baseando-se nas informações históricas

Vantagens
Operação resiliente(mudanças em páginas web não impactam a solução)


Desvantagens
Complexidade
Menor precisão


Alternativa C - Solução por LLM

Abordagem

Perguntar ao modelo qual é o ciclo de suporte de versões específicas de cada produto.

Vantagens
Facilidade de uso

Desvantagens
Risco de informações inconsistentes
Risco de alucinação

Alternativa D - Solução híbrida

Abordagem

Obter através da API os ciclos de suporte que estejam disponíveis e encaminhar para a LLM as páginas web da documentação de serviços que não possuam APIs.

Uma vez criada a estrutura de dados com todos os ciclos de suporte, é possível criar uma automação que verifique a versão de cada serviço e notifique o seu responsável de acordo com a proximidade do fim do suporte padrão.

4. Critérios de comparação

Critério|Regras|ML|LLM|Hibrido
Custo de implantação|baixo|médio|médio|baixo
Custo Operacional|baixo|baixo|baixo|baixo
Templo de implemenetação|baixo|baixo|baixo|baixo|
Risco de erro| medio|medio|medio|baixo
Facilidade de manutenção|media|media|media|alta
Escalabilidade|baixa|baixa|media|media
Governança|alta|media|media|alta

Informações adicionais

Custo de implementação: para esse cenário foi considerado o volume de dados e o tamanho do projeto
Custo Operacional: por ser uma operação de baixo risco, não há necessidade de alto investimento em operacional
Tempo de implementação: consideramos baixo um tempo inferior a 1 mês de trabalho

5. Recomendação

Para o cenário atual, recomendaremos a solução hibrida.

Essa solução aproveita ferramentas mais robustas (APIs) e oferece facilidade para o desafio da leitura semântica de páginas web.

Limitações

Em cenários onde houverem grandes reestruturações da documentação da AWS, é possível que as LLMs possam não encontrar as informações demandadas. Para esses cenários, precisamos que as LLMs sejam explícitas em seus resultados, deixando claro quando a informação buscada não for encontada.

