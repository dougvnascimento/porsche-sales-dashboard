# Histórico de prompts e refinamentos

## 1. Prompt inicial — transcrição da solicitação

> utilizando o recurso de canvas , renderize uma dashboard em HTML ao lado
>
> filtros: modelo da porsche, ano do modelo, cidade e metodo de pagamento
>
> perguntas de negocio e KPI: quais os principais modelos de carro vendidos por cidade, qual o ano de modelo de carro que mais saiu em um periodo, quero insight de carros populares de vendas com base nos dados em cada cidade.
>
> sobre o UX, se baseie no site oficial: https://www.porsche.com/brazil/pt/. tenha uma ar de elegante e refinado

## 2. Refinamento visual e analítico

Após comparar o painel com os prints da aula, solicitei a implementação das melhorias propostas pelo ChatGPT com a mensagem “faça isso”. A proposta aprovada incluía tema escuro premium, banner Porsche 911, detalhes em vermelho e dourado, cards de indicadores, gráficos de barras e rosca, filtro de status, qualidade dos dados e insights dinâmicos.

Decisões analíticas: excluir cancelamentos por padrão, permitir a visão completa de 100 registros, distinguir data da venda de ano-modelo, preservar datas inválidas e mostrar empates em vez de escolher um líder arbitrário.

## 3. Correção da exportação

Ao abrir o HTML exportado pelo navegador, relatei: “Abri e ficou assim, sem formatação”. A análise identificou dependências externas de estilos, scripts, dados e imagem. A versão corrigida incorporou esses recursos ao HTML. Confirmei posteriormente o funcionamento no Edge.

## 4. Prompt consolidado para reprodução

O texto abaixo é uma síntese posterior das instruções e decisões do projeto, não uma transcrição de um único prompt efetivamente enviado.

> Crie um dashboard interativo de vendas Porsche em um único arquivo index.html, com HTML, CSS, JavaScript, dados e imagem incorporados, sem dependências externas. Use apenas as colunas sanitizadas necessárias, sem nomes de clientes ou vendedores. Apresente quantidade de registros, valor total, ticket médio, modelos líderes e ano-modelo dominante. Responda às três perguntas de negócio sobre modelos mais vendidos por cidade, ano-modelo mais vendido por período e preferências locais. Inclua filtros de modelo, ano-modelo, cidade, pagamento, status e período de venda, com opção de limpar filtros. Exclua cancelamentos por padrão, mas permita visualizar todos os registros. Não invente datas inválidas; exclua-as apenas dos recortes por data. Mostre todos os líderes em caso de empate. Utilize tema escuro elegante inspirado na identidade visual da Porsche, com detalhes vermelhos e dourados, banner ilustrativo, gráficos de barras e rosca e indicadores de qualidade. Valide os totais e o funcionamento dos filtros antes da entrega.

## 5. Ferramenta utilizada

ChatGPT, com geração e refinamento de uma aplicação web e posterior exportação standalone. Não foi utilizado o Canvas clássico nem um agente de workspace com skill própria. A comparação com essa segunda metodologia permanece como possibilidade de estudo complementar.
