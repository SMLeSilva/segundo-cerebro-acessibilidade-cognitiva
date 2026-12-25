# Segundo cérebro: acessibilidade cognitiva na web

Notebook especialista criado no [Gemini Notebook](https://notebook.google.com/) (antigo NotebookLM) para o desafio "Treinando uma IA de Aprendizagem: Explore o Poder do NotebookLM", da [DIO](https://www.dio.me/).

**[Abrir o notebook compartilhado](https://notebook.google.com/notebook/f4b61b7c-15a5-4986-b05b-47b3c28aed68)** (somente visualização; o Google pode pedir login)

## Tema e objetivo

> Entender quais barreiras a web cria para pessoas com deficiências cognitivas e de aprendizagem, e quais recomendações podem ser verificadas em uma auditoria automática.

## Fontes

São sete fontes em três formatos: site, PDF e vídeo.

| # | Fonte | Formato | Por que entrou | Limite |
|---|---|---|---|---|
| 1 | [Making Content Usable for People with Cognitive and Learning Disabilities](https://www.w3.org/TR/coga-usable/) | Site (inglês) | Documento do W3C feito pela força-tarefa dedicada ao tema | É orientação, não requisito da WCAG |
| 2 | [Cognitive Accessibility at W3C](https://www.w3.org/WAI/cognitive) | Site (inglês) | Mostra quais diretrizes da WCAG 2 tocam no tema | É uma visão geral, sem detalhes |
| 3 | [Cognitive and learning: abilities and barriers](https://www.w3.org/WAI/people-use-web/abilities-barriers/cognitive) | Site (inglês) | Descreve barreiras e histórias de uso | Não mede a frequência das barreiras |
| 4 | [GAIA: guia com foco em autismo](https://journals-sol.sbc.org.br/index.php/rbie/article/download/6909/3609/33754) (Britto e Pizzolato, UFSCar, 2018) | PDF | Pesquisa brasileira publicada na RBIE, com 28 recomendações | Piloto com 6 profissionais de TI |
| 5 | [Abordagem pedagógica para acessibilidade a neurodivergentes](https://sol.sbc.org.br/index.php/wei/article/download/43127/42893/) (Anunciação, Sarkis e Soares, UFAC, WEI 2026) | PDF | Estudo recente sobre ensinar o tema a desenvolvedores | Grupos sem sorteio; os autores limitam a generalização |
| 6 | [Abilities and Barriers: Cognitive Disabilities](https://www.youtube.com/watch?v=4UaUSbyVFjk) | Vídeo (inglês) | Canal oficial da iniciativa de acessibilidade do W3C | Curto e introdutório |
| 7 | [Acessibilidade Web Cognitiva, por Talita Pagani](https://www.youtube.com/watch?v=gKgeUMWmTQE) | Vídeo | Palestra da coautora do GAIA | Tem cerca de 9 anos; a transcrição automática contém erros |

**Critério:** só entrou fonte com autoria identificada, ligada ao W3C, a pesquisa publicada ou a especialista da área.

## Diretriz do notebook

> Comporte-se como um especialista em acessibilidade cognitiva na web que orienta um estudante de Sistemas de Informação. Responda em português do Brasil, em linguagem simples e com no máximo 200 palavras. Use somente as fontes deste notebook e cite a fonte de cada afirmação. Quando as fontes não responderem, diga isso claramente, sem completar com conhecimento externo. Diferencie o que é requisito da WCAG do que é recomendação complementar, e avise quando uma evidência vier de estudo pequeno ou preliminar.

O chat veio com acesso à **web** e ao **Google Drive** ligado por padrão. Os dois foram desligados antes das perguntas, para as respostas saírem só das sete fontes.

![Diretriz personalizada na tela de configuração](prints/02-diretriz.jpg)
![Acesso à web e ao Google Drive desligado no chat](prints/03-web-e-drive-desligados.jpg)

## Perguntas, respostas e fontes

Aqui vai o resumo. O texto integral, com a fonte de cada citação, está em [respostas-completas.md](respostas-completas.md).

### 1. Quais são as principais barreiras?

Navegação e layout inconsistentes, distrações (pop-ups, reprodução automática, animações), linguagem complexa ou figurada, e processos que exigem memória, como formulários com limite de tempo e senhas.

**Fontes citadas:** 1, 2, 3, 4 e 6.

![Resposta sobre barreiras, com citações](prints/04-resposta-barreiras.jpg)

### 2. O que a WCAG já cobre e o que é só orientação complementar?

A WCAG 2 cobre parte do tema nas diretrizes 1.3, 1.4, 2.2, 2.4, 3.1, 3.2 e 3.3. O *Making Content Usable* vai além, mas segui-lo não é obrigatório para estar em conformidade.

**Fontes citadas:** 1, 2 e 4.

![Resposta sobre a WCAG, ao lado da lista de fontes](prints/01-fontes-e-resposta-wcag.jpg)

### 3. Como o GAIA se compara ao documento do W3C?

Os dois defendem simplicidade, consistência e mais de um formato de conteúdo. O do W3C abrange várias condições e se organiza em 8 objetivos. O GAIA foca em autismo e traz 28 recomendações.

**Fontes citadas:** 1, 2 e 4.

![Comparação entre os guias, com a citação do GAIA aberta](prints/05-comparacao-gaia-w3c-citacao-aberta.jpg)

### 4. O que uma ferramenta automática consegue verificar?

Aspectos técnicos do código. Clareza do texto, facilidade de navegação e compreensão pedem avaliação humana e testes com usuários. As fontes **não trazem uma lista item a item** do que é automatizável, e o notebook avisou isso.

**Fontes citadas:** 1 e 4.

![Resposta com o trecho original do W3C sobre testes automáticos](prints/06-automatico-x-humano-citacao-aberta.jpg)

### 5. Pergunta de controle: qual é a multa para um site não acessível no Brasil?

Essa informação não está nas fontes, de propósito. O notebook respondeu que **não era possível determinar o valor**, em vez de inventar um número.

**Fontes citadas:** 2, 4 e 5.

![O notebook reconhece que as fontes não informam a multa](prints/07-controle-fora-das-fontes.jpg)

### 6. O que dizem a palestra e o estudo da UFAC?

A palestra recomenda layouts previsíveis, conteúdo simples e menos distrações, e lembra que seguir só a WCAG não garante acessibilidade cognitiva. No estudo, 68,3% dos 60 alunos não tinham formação prévia no tema. Depois da oficina, as equipes tiveram médias de 4,08 e 4,40, contra 2,90 do grupo de controle.

**Fontes citadas:** 5 e 7.

![Resposta sobre a palestra e o estudo](prints/08-palestra-e-estudo-ufac.jpg)
![Trecho da palestra que sustenta a resposta](prints/09-palestra-citacao-aberta.jpg)

## O que a IA errou ou exagerou

Abrir as citações mostrou problemas que a leitura da resposta sozinha esconderia:

1. **"1/3 da população" no mapa mental está errado.** A transcrição automática da palestra diz "1.3 da população", provavelmente 1,3%. O Censo 2010, que a palestrante cita, registrou [1,4% de pessoas com deficiência intelectual](https://www.scielo.br/j/rbee/a/r4nbdV8mLHZ7Jw5pFp79R7n/).
2. **"O estudo prova" é forte demais.** A pesquisa da UFAC não sorteou os grupos e teve só 20 alunos na oficina. Ela sugere um efeito, não prova.
3. **Diretriz não é critério de sucesso.** Na pergunta 2, o notebook chamou 1.3, 1.4 e as demais de "critérios de sucesso". São diretrizes; os critérios ficam dentro delas (por exemplo, 1.3.1).
4. **O W3C não "exige".** O slide 6 diz que a força-tarefa de acessibilidade cognitiva "exige" adaptações. O documento dela é orientação complementar.

![Trecho "1.3 da população" selecionado na transcrição](prints/10-erro-1-3-na-transcricao.jpg)

## Materiais gerados

- [Mapa mental (PNG)](materiais/mapa-mental.png), com o erro do "1/3" mantido como saiu da ferramenta
- [Slides (PDF, 13 páginas)](materiais/slides-acessibilidade-cognitiva.pdf), em versão comprimida

![Mapa mental sobre acessibilidade cognitiva na web](materiais/mapa-mental.png)

## O que ficou de aprendizado

- **Desligar web e Drive** faz diferença: sem isso, o notebook pode responder com algo que não passou pela curadoria.
- **Uma pergunta sem resposta nas fontes** é um bom teste para saber se o notebook inventa.
- **Transcrição automática é fonte frágil para números.** Vale conferir no vídeo ou no dado original.
- **Auditoria automática cobre só parte da acessibilidade cognitiva.** O resto depende de pessoas.


Este estudo alimenta a ferramenta [Acessibilidade Digital PcD](https://github.com/SMLeSilva/acessibilidade-digital-pcd), auditoria automática de acessibilidade web e base do meu TCC.
