# Project Charter - ClimaSaúde 2030

## Problema e objetivo

Previsões do tempo e orientações sobre calor e saúde estão em fontes diferentes. O ClimaSaúde 2030 foi criado para reunir essas informações e facilitar sua consulta em uma interface simples.

O público principal são moradores das cinco cidades atendidas que precisam planejar atividades ao ar livre, como deslocamentos a pé ou exercícios. Por exemplo, uma pessoa pode consultar os dias de suas atividades considerando a temperatura máxima e o UV previstos, além de encontrar orientações gerais sobre calor e saúde no mesmo painel. O projeto não recomenda horários específicos nem determina se uma atividade é segura.

## Solução

A aplicação usa Streamlit e FastAPI para apresentar:

- previsão de sete dias em cinco cidades brasileiras, consultada na Open-Meteo;
- temperatura máxima, sensação térmica, índice UV, precipitação e gráficos;
- textos do Ministério da Saúde e da OMS, coletados com Beautiful Soup;
- estatísticas textuais, nuvem de palavras e upload/download de CSV;
- resumo livre com o Qwen local (TP4);
- painel final com seleção automática de trechos coletados (TP5).

No TP5 foi escolhida a **opção 2: sumarização automática com LLM**. O usuário seleciona a cidade e as fontes. O Qwen recebe o contexto climático, escolhe os trechos mais relevantes e a aplicação apresenta os textos originais. Essa abordagem foi adotada após erros observados na geração livre.

## Escopo e limites

O projeto oferece informações educativas. Ele não emite alertas oficiais, não classifica ondas de calor, não prevê doenças nem substitui orientação médica.

O IBGE foi considerado no início, mas não foi integrado à versão final. Também não são medidos indicadores de governança ou desempenho ESG de empresas.

## Metas e critérios de sucesso

| Meta | Verificação |
|---|---|
| Cobertura da previsão | 5 cidades, com 7 dias de previsão por cidade |
| Conteúdo público | Pelo menos 2 fontes institucionais no painel |
| Fidelidade da síntese extrativa | 100% dos trechos exibidos na síntese devem corresponder ao conteúdo coletado |
| Tempo de resposta da síntese | Até 30 segundos nos cenários de teste do ambiente local, após o carregamento do modelo |
| Facilidade de consulta | Encontrar a previsão e um trecho educativo relevante em até 2 minutos em uma consulta simples |

Os testes do TP5 registraram 61 trechos de duas fontes e três chamadas de síntese com tempos de 4,1 a 20,5 segundos. As saídas foram comparadas ao CSV. A meta de tempo de consulta pelo usuário ainda não foi medida e não representa um impacto já comprovado.

Em 23/11/2026 houve testes funcionais com dados externos e Qwen local. A interface também foi executada pelo AppTest. Em 04/12/2026, a conferência no navegador confirmou a navegação, os gráficos, o upload/download e a execução da síntese local. A relevância de todos os resultados possíveis e o tempo de consulta pelo usuário não foram avaliados sistematicamente.

## ESG, ODS e metodologia

O projeto se relaciona ao pilar **Ambiental**, por usar dados climáticos, e ao **Social**, por apresentar informações públicas sobre saúde. O **ODS 13** é o principal, pois a consulta ao clima e aos textos educativos pode apoiar a conscientização e a adaptação ao calor. O **ODS 3** se relaciona ao acesso a informações públicas de saúde, e o **ODS 11**, ao planejamento de atividades na cidade diante de condições climáticas adversas. O benefício esperado é reduzir o tempo necessário para localizar essas informações; não foi medido impacto social ou clínico.

A organização segue o TDSP: compreensão do problema, obtenção e preparação dos dados, modelagem, implantação e aceite. O CRISP-DM foi usado como referência complementar:

| Etapa CRISP-DM | Aplicação no projeto |
|---|---|
| Entendimento do negócio | Problema, público, objetivos e metas neste Charter |
| Entendimento dos dados | Fontes e características no Data Summary Report |
| Preparação dos dados | Coleta, limpeza, CSV/TXT e organização da previsão |
| Modelagem | Integração do Qwen e engenharia de prompts, descritas em `03_modeling/llm_plan.md` |
| Avaliação | Testes e evidências em `05_acceptance/` |
| Implantação | Aplicação local e instruções no README e em `04_deployment/` |

O desenvolvimento ocorreu em etapas: TP1 (protótipo climático), TP2 (interatividade e scraping), TP3 (FastAPI e páginas), TP4 (Qwen local) e TP5 (síntese automática no painel). As versões anteriores permanecem no histórico do GitHub.
