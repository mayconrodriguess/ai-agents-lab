# Manual de instalacao e uso do Gemma 4 local com Open WebUI e Ollama

## Objetivo

Este manual documenta um ambiente local para executar `Gemma 4` com interface web de uso conversacional, permitindo testes, estudos e laboratorios com modelos open source sem depender de um servico cloud.

Ao final da instalacao, o ambiente tera:

- `Ollama` como runtime do modelo
- `Gemma 4` baixado localmente
- `Open WebUI` como interface web
- acesso via navegador em ambiente local

## Visao geral da arquitetura

```text
Usuario -> Navegador -> Open WebUI -> Ollama -> Gemma 4
```

## Aplicacoes praticas

Esse ambiente e util para:

- estudos com IA local
- laboratorios de agentes
- testes de prompts
- copiloto tecnico para documentacao
- apoio a triagem e produtividade tecnica

## Por que usar Open WebUI em vez de conversar direto com o Ollama

O `Ollama` sozinho ja permite executar modelos locais com boa experiencia via terminal e API. Em muitos cenarios isso ja e suficiente.

Neste manual, a escolha por `Open WebUI + Ollama` foi feita porque o objetivo nao e apenas rodar o modelo, mas criar um ambiente mais pratico para uso continuo, estudo e laboratorio.

### Vantagens do Open WebUI

- interface web mais amigavel para uso diario
- historico de conversas mais facil de navegar
- melhor experiencia para testes de prompts
- ambiente mais adequado para estudos e demonstracoes
- organizacao mais clara para uso recorrente
- base melhor para expandir depois com documentos, fluxos e outros recursos

### Quando usar apenas o Ollama

Usar apenas o `Ollama` faz sentido quando o foco e:

- testar rapidamente no terminal
- integrar com scripts
- consumir via API local
- manter o ambiente com o minimo de componentes

### Regra pratica

- `Ollama` e o motor que executa o modelo
- `Open WebUI` e a camada de interface que melhora a usabilidade

Ou seja: este ambiente continua dependendo do `Ollama`, mas ganha uma camada muito melhor de uso quando o `Open WebUI` entra na arquitetura.

## Requisitos

Antes de iniciar, garanta que a maquina tenha:

- Docker Desktop instalado e funcional
- Ollama instalado
- acesso a internet para baixar imagem e modelo
- memoria suficiente para a variante escolhida do modelo

## Componentes utilizados

### Docker Desktop

Responsavel por executar o container da interface web.

Validacao:

```bash
docker --version
docker ps
```

### Ollama

Responsavel por servir o modelo localmente.

Validacao:

```bash
ollama --version
ollama list
```

### Open WebUI

Interface web para conversar com o modelo local.

### Gemma 4

Modelo utilizado neste ambiente local.

## Escolha da variante do modelo

Para laboratorio local, recomenda-se iniciar com:

```bash
ollama pull gemma4:e4b
```

Essa variante oferece um bom ponto de equilibrio para ambiente de estudo e testes locais.

Outras variantes possiveis:

- `gemma4:e2b`
- `gemma4:e4b`
- `gemma4:26b`
- `gemma4:31b`

Se a maquina for mais limitada, considere testar primeiro uma variante menor.

## Etapa 1 - Instalar Docker Desktop

Instale o Docker Desktop e confirme que o daemon esta operacional.

Validacao:

```bash
docker --version
docker ps
```

Se estiver no Windows com WSL, recomenda-se manter a integracao habilitada.

## Etapa 2 - Instalar Ollama

Instale o Ollama e confirme o funcionamento basico.

Validacao:

```bash
ollama --version
ollama list
```

## Etapa 3 - Baixar o modelo

Baixe o modelo localmente:

```bash
ollama pull gemma4:e4b
```

Depois, valide a execucao direta no terminal:

```bash
ollama run gemma4:e4b
```

Envie uma pergunta simples para garantir que o modelo responde localmente.

## Etapa 4 - Subir o Open WebUI

Execute o container:

```bash
docker run -d -p 5000:8080 --add-host=host.docker.internal:host-gateway -v open-webui:/app/backend/data --name open-webui --restart always ghcr.io/open-webui/open-webui:main
```

## Explicacao do comando

- `-d`: executa em background
- `-p 5000:8080`: publica a interface localmente na porta `5000`
- `--add-host=host.docker.internal:host-gateway`: permite acesso a servicos do host
- `-v open-webui:/app/backend/data`: persiste configuracoes e dados
- `--name open-webui`: nome do container
- `--restart always`: reinicio automatico

## Etapa 5 - Acessar a interface

Abra no navegador:

```text
http://localhost:5000
```

Na primeira execucao, o Open WebUI pode solicitar criacao de conta administrativa local.

## Etapa 6 - Validar comunicacao com o Ollama

Se o modelo ja estiver funcional no host, o Open WebUI tende a detectar o backend local corretamente.

Validacoes recomendadas:

- confirmar que o Ollama esta rodando
- confirmar que a porta padrao do Ollama esta acessivel
- confirmar que o container consegue acessar `host.docker.internal`

Teste local da API:

```bash
curl http://localhost:11434/api/chat -d "{\"model\":\"gemma4:e4b\",\"messages\":[{\"role\":\"user\",\"content\":\"Ola\"}]}"
```

Se houver resposta, o runtime local esta operacional.

## Etapa 7 - Teste funcional

Na interface web:

1. selecione o modelo `gemma4:e4b`
2. envie uma mensagem curta
3. valide tempo de resposta
4. compare com a execucao direta no terminal

## Casos de teste recomendados

- resumo de documentacao tecnica
- geracao de checklist operacional
- reescrita de procedimentos
- apoio a triagem inicial de incidente

## Operacao do ambiente

### Ver containers em execucao

```bash
docker ps
```

### Ver logs do Open WebUI

```bash
docker logs -f open-webui
```

### Parar o container

```bash
docker stop open-webui
```

### Iniciar novamente

```bash
docker start open-webui
```

### Remover o container

```bash
docker rm -f open-webui
```

### Ver modelos locais no Ollama

```bash
ollama list
```

## Problemas comuns

### A interface nao abre

Verifique:

- se a porta `5000` ja esta ocupada
- se o container foi criado corretamente
- se o servico esta acessivel em `http://localhost:5000`

Se necessario, altere a porta publicada:

```bash
docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway -v open-webui:/app/backend/data --name open-webui --restart always ghcr.io/open-webui/open-webui:main
```

### O Open WebUI abre, mas o modelo nao responde

Verifique:

- se o modelo foi baixado com `ollama pull`
- se o Ollama responde em `localhost:11434`
- se o nome do modelo selecionado esta correto

### O ambiente ficou pesado

Possiveis causas:

- modelo grande demais
- RAM insuficiente
- CPU saturada
- pouco espaco livre em disco

Mitigacoes:

- preferir `gemma4:e4b`
- testar uma variante menor
- fechar processos pesados em paralelo

## Usos recomendados em laboratorio

Depois da instalacao, este ambiente pode ser usado para:

- assistente local de triagem
- copiloto para documentacao tecnica
- resumidor de tickets
- gerador de playbooks
- revisao de runbooks e procedimentos

## Evolucoes sugeridas

- trocar `docker run` por `docker compose`
- criar um ambiente versionado por projeto
- testar outros modelos locais na mesma estrutura
- integrar com fluxos de agentes do repositorio

## Resumo de instalacao

1. instalar Docker Desktop
2. instalar Ollama
3. baixar `gemma4:e4b`
4. subir Open WebUI com Docker
5. abrir `http://localhost:5000`
6. validar resposta do modelo local
