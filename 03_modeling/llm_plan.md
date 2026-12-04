# Modelo de linguagem - ClimaSaúde 2030

## Modelo escolhido

O projeto usa o **Qwen2.5-0.5B-Instruct**, disponível no Hugging Face. Por ser pequeno, pode ser executado em CPU, sem contratar uma API paga. Ele é carregado localmente com PyTorch e Transformers depois do download inicial. O modelo possui aproximadamente 0,5 bilhão de parâmetros, seus pesos ocupam cerca de 1 GB e sua licença é Apache 2.0 ([licença](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct/blob/main/LICENSE)).

Uma alternativa seria o [FLAN-T5-small](https://huggingface.co/google/flan-t5-small), um modelo texto-para-texto menor, também disponível localmente sob licença Apache 2.0. O Qwen foi mantido por aceitar instruções em formato de conversa, oferecer suporte ao português e já funcionar na aplicação com CPU. O FLAN-T5-small poderia exigir menos recursos, mas não foi testado neste projeto. A comparação é baseada nas características documentadas dos modelos, não em um benchmark.

## TP4 e TP5

No **TP4**, a rota `POST /processar_texto` passou a gerar resumos livres de textos informados pelo usuário. Essa função continua disponível, mas pode conter imprecisões.

No **TP5**, a rota `POST /sintese` utiliza os textos que foram coletados do Ministério da Saúde e da OMS. O modelo recebe trechos numerados e a previsão da cidade selecionada como contexto. O prompt pede a escolha dos trechos mais relevantes sobre calor, saúde e prevenção, preferindo orientações gerais a alertas antigos ou referências bibliográficas.

O programa limita a resposta do Qwen aos números dos trechos existentes. Depois, exibe os parágrafos originais selecionados, sem reescrevê-los. Esse procedimento é chamado **sumarização extrativa**. As informações da OMS permanecem em inglês.

A mudança foi feita após testes em que o resumo livre afirmou uma emergência climática sem respaldo na previsão. A seleção extrativa reduz o risco de frases inventadas, mas a fonte e a data ainda devem ser conferidas.

## Processamento e limites

Os textos são divididos conforme os tokens aceitos pelo modelo, sem descartar silenciosamente o final. O processamento é sequencial e pode demorar em CPU. A API informa erro quando os dados são inválidos, quando o modelo não está instalado ou quando não é possível concluir a geração.

Em **23/11/2026**, foram testadas sínteses com o Qwen real em três cenários: apenas Ministério da Saúde, apenas OMS e ambas as fontes. Os resultados foram confrontados com o CSV. Os tempos e saídas estão em `05_acceptance/evidencias/api_real.json`.

Fonte: https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct

## Ajuste da entrega final

Na conferência de 04/12/2026, o Qwen selecionou um comunicado antigo sobre uma onda de calor. Como esse trecho poderia ser confundido com a previsão atual, ele foi excluído dos candidatos à síntese no painel, mantendo o CSV original e a seleção dos demais trechos pelo modelo. Esse filtro pontual não garante a atualização ou relevância de todos os outros textos.
