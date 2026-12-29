# Porsche Sales Dashboard

Dashboard interativo de análise comercial desenvolvido como atividade do curso Criando Agentes de Tratamento de Dados, da DIO.

## Acesso ao dashboard

**[Acessar o dashboard publicado](https://dougvnascimento.github.io/porsche-sales-dashboard/)**

[Repositório do projeto](https://github.com/dougvnascimento/porsche-sales-dashboard)

## Objetivo e perguntas de negócio

Transformar uma planilha de vendas em uma aplicação web interativa, independente do Excel.

| Pergunta | Visualização | Por que analisar? |
|---|---|---|
| Quais modelos são mais vendidos por cidade? | Gráfico de barras com filtro de cidade | Identificar preferências locais e orientar o mix de produtos. |
| Qual ano-modelo apresenta maior saída em determinado período? | Gráfico de rosca | Identificar a demanda por ano-modelo, distinguindo-o da data da venda. |
| Quais carros são mais populares em cada cidade? | Ranking e insights por cidade | Apoiar decisões comerciais, observando empates e o tamanho da amostra. |

## Preparação dos dados

A base original contém 100 registros e 21 colunas. Foram mantidas nove colunas sanitizadas na planilha tratada, com preços, anos e quilometragem convertidos em números, datas válidas em formato de data e valores sem fórmulas. Nomes de clientes e vendedores e colunas brutas foram removidos. As 24 datas inválidas foram preservadas como INVALID, sem imputação. Os sete cancelamentos foram mantidos para permitir comparação por status.

O dashboard utiliza sete campos: data, modelo, ano-modelo, preço, pagamento, cidade e status. Estado e quilometragem permanecem na planilha tratada, mas não alimentam os gráficos atuais.

## Indicadores de referência

| Indicador | Todos os registros | Sem cancelamentos |
|---|---:|---:|
| Registros | 100 | 93 |
| Cidades | 79 | 73 |
| Valor total (USD) | 12.827.800,50 | 12.202.550,50 |
| Ano-modelo líder | 2024 | 2024 |
| Registros do ano-modelo líder | 29 | 29 |

Os valores representam preços registrados, não necessariamente receita realizada: a base inclui status pendentes e outros status não concluídos. Os resultados são descritivos da amostra e não representam todo o mercado Porsche.

## Desenvolvimento e refinamento

Utilizei o ChatGPT para gerar uma aplicação HTML interativa, inicialmente hospedada em um site privado do ChatGPT. O Canvas clássico mostrado na aula não foi utilizado nesta execução, nem foi criado um Workspace Agent com skill própria. A metodologia adotada foi a geração e o refinamento em linguagem natural.

O prompt inicial definiu filtros, perguntas de negócio e uma referência visual no site oficial da Porsche. Na segunda versão, adotei tema escuro, vermelho e dourado, banner ilustrativo gerado por IA, gráfico de rosca, filtro de status e período, tratamento de empates e indicadores de qualidade dos dados. O histórico está em [prompts.md](prompts.md).

Ao exportar o HTML pelo código-fonte do navegador, a página perdeu a formatação e a interatividade porque dependia de arquivos CSS, JavaScript e imagem separados. A solução foi reconstruir a versão standalone, incorporando estilos, scripts, dados e imagem em um único arquivo `index.html`.

## Como executar

Abra `index.html` em um navegador moderno. Não é necessário instalar dependências ou manter o Excel aberto. Use os filtros de modelo, ano-modelo, cidade, pagamento, status e período. A seleção inicial exclui cancelamentos; selecione todos os registros para reproduzir a visão completa. Datas inválidas não entram em recortes por período.

## Tecnologias e arquivos

- HTML, CSS e JavaScript: estrutura, aparência e interatividade.
- Excel: fonte de dados tratada.
- ChatGPT: apoio à análise, programação e refinamento.
- `index.html`: aplicação autossuficiente.
- `base-porsche-sanitizada.xlsx`: base tratada.
- `prompts.md`: histórico de instruções e refinamentos.

## Validação e evidências

A versão standalone foi testada localmente no Microsoft Edge e, em 29/12/2026, publicada no GitHub Pages. O autor confirmou o carregamento da página, imagem, indicadores, gráficos, filtros, limpeza dos filtros e acesso em janela anônima.

### Visão geral — sem cancelamentos

![Dashboard geral](evidencias/dashboard-geral.png)

### Visão filtrada — ano-modelo 2024

![Dashboard filtrado](evidencias/dashboard-filtrado.png)

O recorte apresenta 29 registros em 27 cidades, valor exibido de US$ 4.740.800 e ticket médio de US$ 163.476. Os modelos 911 Dakar e Macan GTS empatam na liderança com três registros cada. O recorte representa 31,2% dos registros e aproximadamente 38,9% do valor sem cancelamentos.

## Privacidade e identidade visual

Projeto educacional independente, sem vínculo oficial com a Porsche. A referência visual é o site oficial da marca; o banner foi gerado por IA. É necessário confirmar a autorização para divulgar os dados comerciais, mesmo sem nomes pessoais, pois os dados incorporados ao HTML são acessíveis aos visitantes.

## Autor

Douglas Vitor do Nascimento — projeto educacional DIO.
