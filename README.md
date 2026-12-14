# Skills de Carreira para o Claude

> **Base deste fork.** A versão original de Pâmela Lisboa está no commit [`47d84f1`](https://github.com/vandaimer/skills-de-carreira/tree/47d84f191df147acb79e47bf5ed304e7b612cfce), marcado como `base-fork`. Para comparar as três skills com a base, rode `git diff 47d84f1 HEAD -- "carreira-*/SKILL.md"`. Para consultar um arquivo original sem alterar sua cópia, use `git show 47d84f1:carreira-captura/SKILL.md`.

Um conjunto de três skills para o Claude que ajudam você a cuidar da própria carreira a partir de uma única fonte da verdade: o seu **repertório de carreira**, um documento com as suas experiências profissionais registradas no formato que os recrutadores usam nas entrevistas.

Eu criei essas skills para uso próprio, mas pensando em quem está enviando muitos currículos e cansou de reescrever a própria história do zero a cada vaga. A ideia é simples: você conta cada experiência uma vez, com calma e com detalhe, e depois reaproveita esse material para currículos, entrevistas e LinkedIn, sem que a IA invente resultados, cargos ou números que você não consegue sustentar numa conversa.

## Por que um repertório

Quem já pediu para uma IA "melhorar o currículo" provavelmente recebeu de volta um texto bonito, cheio de verbos fortes e números redondos que nunca existiram. Isso funciona até a primeira pergunta do recrutador.

As skills partem do caminho oposto. Tudo o que elas produzem precisa estar apoiado numa entrada do repertório, identificada por um código (por exemplo, `ACME-001`), e cada currículo ou sugestão de perfil vem acompanhado de um rastreio que mostra de qual trecho saiu cada afirmação. Quando a vaga pede algo que você ainda não comprova, isso aparece como lacuna para você decidir o que fazer, e não como uma frase bem escrita para disfarçar.

## As três skills

### `carreira-captura`: registrar experiências

É por onde tudo começa. Você conta uma história profissional do seu jeito, por texto ou por áudio, e o Claude conduz uma entrevista como faria um recrutador exigente, em rodadas curtas de perguntas, até chegar ao detalhe do que aconteceu, do que foi decisão sua e do que foi do time.

No final, a história vira uma entrada no formato **STAR + Aprendizado** (Situação, Tarefa, Ação, Resultado e o que você faria diferente hoje), com a fonte de cada número, os limites do que você pode afirmar, as perguntas de entrevista que ela responde e uma versão resumida em inglês. Nada é gravado sem a sua aprovação.

No primeiro uso, a skill também ajuda a definir o seu **posicionamento**: que cargos você quer, em que mercado, o que não quer de jeito nenhum e qual é o plano B. É esse posicionamento que dá critério para as outras duas skills. Se o repertório ainda não existe, ela cria a partir de um modelo pronto.

### `carreira-candidatura`: preparar para uma vaga

Quando você trouxer uma vaga, a skill lê o repertório inteiro e entrega o que você precisar para aquele processo:

- **Mapa de aderência**, com cada requisito da vaga classificado como comprovado, parcial ou lacuna, e uma leitura franca dos seus pontos mais fortes e das perguntas difíceis que provavelmente vão aparecer.
- **Currículo personalizado**, no idioma da vaga, em formato simples que os sistemas de triagem conseguem ler, com as palavras-chave da vaga usadas só onde existe evidência e um rastreio que liga cada linha ao trecho do repertório que a sustenta.
- **Preparação para as etapas**, com perguntas prováveis, a história recomendada para cada uma e perguntas que você pode fazer à empresa. Se você quiser, ela conduz uma simulação de entrevista, uma pergunta por vez.

Ao final, a vaga fica registrada no repertório, o que alimenta a auditoria do LinkedIn.

### `carreira-auditoria-linkedin`: revisar o perfil

Compara três coisas: o que o seu LinkedIn diz hoje, o que o repertório comprova e o que as vagas que você analisou estão pedindo. A pergunta principal é se você **aparece nas buscas** pelos termos que os recrutadores pesquisam.

O relatório traz um ranking de palavras-chave calculado a partir das vagas, os ajustes prioritários, sugestões de título e de "Sobre" com a evidência de cada afirmação, as contradições entre o perfil e o repertório, as lacunas de mercado e os pontos de estrutura do perfil que estão pendentes. Quando o perfil afirma algo que não está registrado, a skill pergunta antes de sugerir qualquer corte, porque ausência no repertório não significa que a informação seja falsa.

Ela não edita o seu LinkedIn e só roda quando você pede.

## Como as skills conversam

```
                                          ┌──────────────────────────┐
carreira-captura      ── escreve ───────► │                          │
                         experiências     │                          │
                                          │  Repertório de carreira  │
carreira-candidatura  ◄─ lê experiências  │                          │
                      ── registra vagas ► │                          │
                                          │                          │
carreira-auditoria    ◄─ lê experiências  │                          │
  -linkedin              e vagas          └──────────────────────────┘
```

A captura escreve as experiências, a candidatura usa essas experiências e registra as vagas analisadas, e a auditoria usa as duas coisas para entender o que o mercado está pedindo e o que você já consegue provar. Quanto mais histórias e vagas o repertório tiver, melhor fica o resultado das outras duas.

## Princípios que valem para as três

- **Nada inventado.** Só entra o que você disse. Campo sem informação fica marcado como `a confirmar`.
- **Número com fonte.** Todo dado indica de onde veio, e estimativa aparece como estimativa.
- **Verbo do tamanho do seu papel.** Se você participou de um projeto, o texto não diz que você liderou. Automação comum não vira "IA".
- **O que você não pode afirmar também é registrado**, e nenhum texto gerado pode contradizer isso.
- **Contas feitas com código**, como anos de experiência e porcentagens, e não estimadas pela IA.
- **Nada é gravado sem a sua aprovação.**

## Do que você precisa

- Uma conta no Claude com skills habilitadas (em planos individuais, a opção de criação e edição de arquivos precisa estar ligada nas configurações).
- Um lugar para guardar o repertório. Eu recomendo um Google Doc conectado ao Claude, porque assim as skills conseguem ler e atualizar sempre o mesmo documento de qualquer dispositivo. Um arquivo local também funciona.
- Para a auditoria do LinkedIn, o ideal é ter um navegador conectado ao Claude, para que ele leia o seu perfil já logado. Sem isso, você pode exportar o perfil em PDF ou colar o texto das seções.

## Instalação

Cada skill é uma pasta com um arquivo `SKILL.md`. Para usar no Claude:

1. Baixe este repositório.
2. Compacte cada pasta de skill em um arquivo ZIP separado. O ZIP precisa conter a própria pasta (por exemplo, `carreira-captura/SKILL.md`), e não apenas o arquivo solto.
3. No Claude, vá em **Customize > Skills**, clique em **+**, depois em **Create skill** e escolha **Upload a skill**.
4. Envie os três ZIPs e confira se as skills estão ativadas.

Se você usa o Claude Code, as skills habilitadas na sua conta também aparecem lá. Outra opção é copiar as pastas para `~/.claude/skills/`.

Os caminhos dos menus mudam com o tempo. Se algo estiver diferente, a [central de ajuda do Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude) traz a versão atualizada.

## Como começar

Você não precisa chamar as skills pelo nome. Algumas frases que funcionam bem:

- *"Quero montar meu repertório de carreira."* (primeira vez)
- *"Quero registrar a história de quando reestruturei o time de atendimento."*
- *"Tenho essa vaga aqui, me ajuda a ver se faz sentido e a montar o currículo?"* (e cole o link ou o texto)
- *"Tenho uma entrevista com a liderança na quinta, me prepara?"*
- *"Faz uma auditoria do meu LinkedIn."*

Uma sugestão de ordem: comece definindo o posicionamento e registrando de três a cinco experiências antes de usar a candidatura. Com menos que isso, os currículos saem magros e a skill vai avisar.

## Exemplos

Para ver como tudo isso fica na prática, a pasta `exemplos/` traz o material de uma pessoa fictícia, a Carla, que trabalha com Customer Success:

- [`repertorio-exemplo.md`](exemplos/repertorio-exemplo.md) mostra um repertório preenchido, com posicionamento, dados de base, uma conquista, um fracasso, a fila de próximas capturas e uma vaga registrada.
- [`candidatura-exemplo.md`](exemplos/candidatura-exemplo.md) mostra o que sai da skill de candidatura para uma vaga: o mapa de aderência, um trecho do currículo, o rastreio de cada linha e o que foi cortado ou reescrito porque o repertório não sustentava.

Vale olhar principalmente a parte do que foi cortado, porque é ali que fica claro como as regras funcionam.

## Limites

As regras das skills reduzem bastante o risco de exagero, mas não substituem a sua revisão. Leia cada currículo e cada sugestão antes de usar e confirme em cada linha que a ação foi sua, que os números estão na escala certa e que você conseguiria detalhar aquele ponto numa entrevista.

Os limites e recursos do LinkedIn citados na auditoria também mudam com frequência, então trate essas recomendações como referência e confira na própria plataforma.

## Estrutura do repositório

```
carreira-captura/
  SKILL.md
carreira-candidatura/
  SKILL.md
carreira-auditoria-linkedin/
  SKILL.md
exemplos/
  repertorio-exemplo.md
  candidatura-exemplo.md
LICENSE
README.md
```

## Contribuições

Se você usar as skills e encontrar algo que não funcionou bem, ou tiver uma ideia de melhoria, abra uma issue ou me chame no [LinkedIn](https://www.linkedin.com/in/pamlisboa/). Vou gostar de saber como foi a experiência.

## Autora

Feito por **Pâmela Lisboa**. Trabalhei onze anos no Asaas, onde entrei como programadora e construí a área de People até chegar a VP of People, e hoje estudo como a IA pode apoiar quem trabalha com pessoas e quem está buscando o próximo passo na carreira.

## Referências

As práticas de busca por palavras-chave, de ranking de termos a partir de vagas e de formato de currículo usadas nas skills de candidatura e de auditoria do LinkedIn foram inspiradas no workshop de LinkedIn e Resume com IA do Leandro Baptista, apresentado no Global Career Summit de 2026. A forma de aplicar essas práticas, com o repertório como fonte única e sem estimativas feitas pela IA, é minha.

## Licença

Este projeto está sob a [licença MIT](LICENSE). Você pode usar, copiar, adaptar e redistribuir as skills livremente, inclusive para fins comerciais, desde que mantenha o aviso de autoria e de licença.
