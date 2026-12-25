# Respostas completas do notebook

Texto gerado pelo Gemini Notebook em 25/12/2026, com acesso à web e ao Google Drive desligado. Os números entre colchetes são as citações de cada resposta, e a fonte de cada uma está logo abaixo dela. As sugestões de próxima pergunta, no fim de cada resposta, foram omitidas.

As respostas estão como saíram, inclusive nos pontos corrigidos na seção "O que a IA errou ou exagerou" do [README](README.md).

## 1. Quais são as principais barreiras que a web cria para pessoas com deficiências cognitivas e de aprendizagem?

Olá! Como futuro profissional de Sistemas de Informação, é essencial conhecer as barreiras digitais para projetar sistemas verdadeiramente inclusivos [1]. As principais barreiras na web para pessoas com deficiências cognitivas incluem:

1. **Navegação e Layout**: Estruturas e menus complexos ou inconsistentes, falta de hierarquia visual e blocos longos de texto sem imagens de apoio [1, 2, 3].
2. **Distrações**: Janelas pop-up, áudios/vídeos com reprodução automática e conteúdos piscantes ou animados [1, 2, 4].
3. **Linguagem**: Frases complexas, termos incomuns e metáforas não literais [2, 5].
4. **Processos e Autenticação**: Formulários extensos com tempo limite (*time-out*) e logins multi-etapas que exigem memorizar senhas ou impedem o uso do recurso de colar [2, 5, 6].

**Requisitos WCAG vs. Recomendações Complementares**: A WCAG estabelece requisitos formais de acessibilidade (como previsibilidade e opções para suspender animações ou ajustar limites de tempo) [2, 7], enquanto documentos como o *Content Usable* da W3C e o guia GAIA fornecem orientações complementares e padrões de design estendidos [8, 9, 10].

**Nota sobre evidências**: Resultados sobre o desconhecimento dos desenvolvedores e a aceitação de guias de acessibilidade derivam de estudos exploratórios e preliminares [11, 12].

**Fontes das citações**
- [1], [2], [7]: Cognitive and learning (W3C WAI)
- [3], [5], [6]: Making Content Usable (W3C)
- [4]: Abilities and Barriers: Cognitive Disabilities (vídeo, W3C WAI)
- [8]: Cognitive Accessibility at W3C
- [9], [10], [11], [12]: GAIA (Britto e Pizzolato, 2018)

## 2. O que a WCAG já cobre sobre acessibilidade cognitiva e o que fica apenas como orientação complementar do W3C?

Como futuro profissional de Sistemas de Informação, é fundamental compreender a distinção entre normas obrigatórias e orientações adicionais do W3C.

**Requisitos da WCAG (Normas de Conformidade)**: A WCAG 2 inclui aspectos cognitivos em suas diretrizes formais [1], representadas por critérios de sucesso como Adaptável (1.3), Distinguível (1.4), Tempo Suficiente (2.2), Navegável (2.4), Legível (3.1), Previsível (3.2) e Assistência de Entrada (3.3) [2].

**Orientação Complementar (W3C Content Usable)**: Como os padrões atuais da WCAG não cobrem todas as necessidades cognitivas [3], o W3C publicou a Nota Informativa *Making Content Usable for People with Cognitive and Learning Disabilities* ("Content Usable") [4]. Trata-se de uma orientação complementar, cujo cumprimento não é obrigatório para obter conformidade com a WCAG [5, 6]. O documento aborda barreiras não contempladas na norma [7], oferecendo padrões práticos para logins sem exigência de memória ou cálculos [8, 9], suporte à personalização [10] e métodos para testes de usabilidade [11].

**Alerta de evidência**: Dados sobre o desconhecimento dos desenvolvedores quanto a essas diretrizes decorrem de estudos exploratórios e preliminares [12, 13].

**Fontes das citações**
- [1], [12], [13]: GAIA (Britto e Pizzolato, 2018)
- [2], [3], [4], [5]: Cognitive Accessibility at W3C
- [6] a [11]: Making Content Usable (W3C)

## 3. Compare o guia GAIA com o documento Making Content Usable do W3C: no que concordam, no que diferem e quais são as limitações de cada um?

Como futuro profissional de Sistemas de Informação, analisar esses dois materiais fortalece sua visão sobre o design inclusivo.

**Convergências**: Ambos propõem recomendações complementares às normas tradicionais para mitigar barreiras cognitivas, defendendo simplicidade, consistência e multimodalidade, o que melhora a usabilidade geral [1, 2, 3, 4].

**Divergências**:
- **Escopo**: O *Making Content Usable* (W3C) abrange diversas condições (dislexia, TDAH, demência) organizadas em 8 objetivos [1, 5, 6]. O *GAIA* foca especificamente no Transtorno do Espectro Autista (TEA) [7, 8].
- **Estrutura**: O GAIA sistematiza 28 recomendações associadas a características do autismo, com orientações de "por que" e "como fazer" [9, 10].

**Limitações**:
- **Making Content Usable**: Trata-se de uma orientação complementar informativa, sem caráter de requisito obrigatório para conformidade com a WCAG [1, 11].
- **GAIA**: Voltado ao autismo [8]. **Alerta de evidência**: Sua avaliação prática decorre de um estudo piloto preliminar com amostra pequena (6 profissionais de TI), apontando a necessidade de maior clareza e de um glossário técnico [7, 12, 13, 14].

**Fontes das citações**
- [1], [2], [5], [6]: Making Content Usable (W3C)
- [3], [4], [7], [8], [9], [10], [12], [13], [14]: GAIA (Britto e Pizzolato, 2018)
- [11]: Cognitive Accessibility at W3C

## 4. Segundo as fontes, quais recomendações de acessibilidade cognitiva poderiam ser verificadas por uma ferramenta automática e quais exigem avaliação humana ou testes com usuários?

Como futuro profissional de Sistemas de Informação, entenda que a verificação da acessibilidade cognitiva tem limites claros quanto à automação.

**Avaliação Automática vs. Humana**: Ferramentas automáticas cobrem prioritariamente aspectos técnicos de código e requisitos formais de conformidade da WCAG [1, 2]. No entanto, as fontes enfatizam que testes automáticos não conseguem avaliar a usabilidade real nem se a informação é compreensível para pessoas com deficiências cognitivas [1].

Recomendações sobre clareza textual, facilidade de navegação, leiaute previsível e suporte visual exigem avaliação humana, inspeções de design e testes de usabilidade diretos com os usuários [3, 4, 5].

**Requisitos WCAG vs. Orientações Complementares**: A WCAG estabelece os requisitos formais de acessibilidade [2], enquanto documentos como o *Content Usable* (W3C) e o *GAIA* trazem orientações complementares não obrigatórias [6, 7]. As fontes não fornecem uma lista exaustiva item a item dividida por tipo de ferramenta, pois ressaltam que a cognição exige validação humana [1].

**Alerta de evidência**: Os dados sobre inspeção prática de recomendações no GAIA derivam de um estudo piloto preliminar com amostra pequena (6 profissionais) [8].

**Fontes das citações**
- [1], [3], [4], [5], [6]: Making Content Usable (W3C)
- [2], [7], [8]: GAIA (Britto e Pizzolato, 2018)

## 5. Qual é o valor da multa prevista na lei brasileira para um site que não é acessível?

*Pergunta de controle: a resposta não está nas fontes.*

Como futuro profissional de Sistemas de Informação, é importante notar que as fontes deste notebook não informam o valor de multa para sites inacessíveis na legislação brasileira.

As fontes citam a Lei Brasileira de Inclusão (LBI - Lei nº 13.146/2015) em suas referências bibliográficas [1], mas não detalham se há ou qual seria o valor de sanção financeira ou penalidade aplicada a sítios web [1]. Portanto, com base estritamente nos materiais fornecidos, não é possível determinar esse valor.

**Requisitos WCAG vs. Orientações Complementares**: Em termos de conformidade e aspectos normativos, a referência central costuma ser os requisitos formais da WCAG [2]. Já documentos como o *Making Content Usable* (W3C) e o guia *GAIA* funcionam como orientações complementares e não obrigatórias para conformidade técnica [3, 4].

**Fontes das citações**
- [1]: Uma abordagem prática pedagógica (UFAC, WEI 2026)
- [2], [3]: Cognitive Accessibility at W3C
- [4]: GAIA (Britto e Pizzolato, 2018)

## 6. O que a palestra da Talita Pagani recomenda na prática para quem desenvolve sites, e o que o estudo da UFAC (WEI 2026) mostra sobre ensinar acessibilidade cognitiva a desenvolvedores?

Na palestra, Talita Pagani recomenda simplificar conteúdos e adotar layouts previsíveis e diretos, com navegação clara, suporte multimodal e redução de distrações [1]. Ela destaca que seguir apenas os requisitos formais da WCAG não garante acessibilidade cognitiva, tornando essenciais recomendações complementares para processamento de linguagem e leitura [1].

Já o estudo da UFAC (WEI 2026) analisou o ensino de acessibilidade cognitiva para 60 estudantes de programação [2]. Inicialmente, 68,3% dos alunos não tinham capacitação prévia na área [2]. Após uma oficina prática com um guia especializado, o grupo experimental obteve notas de desempenho significativamente superiores (médias de 4,08 e 4,40) em relação ao grupo controle (2,90) [2]. O estudo prova que incluir treinos práticos na formação em computação capacita os futuros profissionais a aplicar o design inclusivo [2].

**Alerta de evidência**: Os dados da UFAC derivam de uma pesquisa aplicada com amostragem educacional delimitada (60 alunos) [2].

**Fontes das citações**
- [1]: Acessibilidade Web Cognitiva, por Talita Pagani (vídeo)
- [2]: Uma abordagem prática pedagógica (UFAC, WEI 2026)
