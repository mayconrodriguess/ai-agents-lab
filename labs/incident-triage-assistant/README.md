# Lab de Triagem de Incidentes com Assistente de IA

## Objetivo

Este lab mostra como projetar um assistente de IA leve para a triagem de primeiro atendimento em operações de infraestrutura e segurança.

O objetivo não é substituir um analista. O objetivo é reduzir o esforço manual nos primeiros minutos de um incidente por meio de:

- organizar o contexto inicial
- identificar o impacto provável
- sugerir os próximos passos técnicos de verificação
- gerar uma nota de repasse limpa para NOC ou SOC

## Problema que este lab resolve

As equipes frequentemente perdem tempo porque os alertas chegam com pouco contexto. O analista ainda precisa responder às mesmas primeiras perguntas:

- o que mudou
- qual serviço foi afetado
- quais sistemas estão envolvidos
- o que deve ser verificado primeiro

Este lab propõe um fluxo assistido por IA para padronizar essa primeira resposta.

## Arquitetura sugerida

1. Fontes de entrada
   - alertas de monitoramento
   - eventos de firewall ou VPN
   - texto de tickets
   - anotações do analista

2. Responsabilidades do agente
   - normalizar o resumo do incidente
   - classificar a severidade
   - inferir os domínios técnicos mais prováveis
   - propor as primeiras verificações técnicas
   - produzir uma nota curta de escalonamento

3. Artefatos de saída
   - resumo do incidente
   - checklist recomendado
   - próximas ações
   - texto de escalonamento

## Design mínimo de prompt

```text
Você é um assistente de triagem operacional para equipes de infraestrutura e segurança.

Dado um alerta, retorne:
1. um resumo curto
2. o domínio provavelmente afetado
3. uma sugestão de severidade
4. as 5 primeiras verificações técnicas
5. uma nota de escalonamento para o próximo analista

Seja prático, conciso e evite suposições sem evidência.
```

## Exemplo de caso de uso   

### Entrada

```text
Usuários de VPN relatam falhas intermitentes de conexão após uma alteração em política de firewall.
O monitoramento mostra perda de pacotes em um link de borda e múltiplas falhas de negociação IKE.
```

### Saída esperada

   - domínio: firewall / VPN / conectividade
   - severidade: média a alta, dependendo do impacto para os usuários
   - primeiras verificações:
      - validar alterações recentes no firewall
      - inspecionar túneis ativos
      - revisar erros de negociação IKE
      - validar rota e correspondência de política
      - comparar o comportamento entre os links

## Extensões do lab

   - adicionar saída estruturada em JSON
   - integrar com sistemas de tickets
   - conectar a amostras de logs sanitizados
   - comparar prompts diferentes para avaliar a qualidade da triagem
   - pontuar a resposta da IA com base em um checklist de analista

## Por que isso é útil em um portfólio

Esse tipo de lab demonstra pensamento prático:

   - IA aplicada a um fluxo operacional real
   - clareza operacional em vez de demos genéricas
   - padrão reutilizável para times de NOC, SOC, suporte e infraestrutura
