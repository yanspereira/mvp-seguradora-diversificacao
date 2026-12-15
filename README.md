# Diversificação de carteiras e sinistralidade no mercado brasileiro de seguros

MVP de Análise de Dados e Boas Práticas · Yan Pereira

[Abrir o notebook no Google Colab](https://colab.research.google.com/github/yanspereira/mvp-seguradora-diversificacao/blob/main/MVP_Analise_Diversificacao_Seguros.ipynb)

## Perguntas

1. Como mudou a participação dos três maiores ramos nos prêmios diretos de cada seguradora entre 1995 e 2025?
2. De 2014 a 2025, como a sinistralidade bruta mediana se compara entre seguradoras com concentração acima e até a mediana de cada ano?

## Método

A concentração considera os ramos com saldo anual positivo de prêmio direto. A sinistralidade bruta divide os sinistros ocorridos pelos prêmios ganhos de todos os ramos quando o prêmio ganho anual é positivo. A comparação é descritiva e não permite atribuir efeitos causais à diversificação.

## Reprodução

Abra o notebook no Colab e execute todas as células em ordem em uma nova sessão Python com internet. A seção 3 registra as versões das dependências e carrega automaticamente o [arquivo ZIP](https://raw.githubusercontent.com/yanspereira/mvp-seguradora-diversificacao/97926d7937d3edb85e693a466f896deef800c1d2/dados/Ses_seguros.zip). A seção 5.5 verifica a integridade das bases finais.

Fonte — [Sistema de Estatísticas da SUSEP](https://www2.susep.gov.br/menuestatistica/SES/principal.aspx), tabela SES_Seguros, referência setembro de 2026. O recorte exclui 2026 por ter apenas nove meses na cópia utilizada.
