---
name: "carreira-auditoria-linkedin"
description: "Use só quando a pessoa pedir uma auditoria ou revisão do LinkedIn ou quiser conferir os ajustes de uma auditoria anterior com base no repertório e nas vagas."
---

# Auditoria do LinkedIn a partir do repertório de carreira

Esta skill compara três coisas: o que o **perfil de LinkedIn** diz hoje, o que o **repertório de carreira** comprova e o que as **vagas analisadas** pedem. O resultado é um relatório com sugestões de ajuste. A skill não edita o LinkedIn; quem aplica as mudanças é a pessoa.

Ela só roda quando a pessoa pede. Não agende execuções.

O critério principal da auditoria é a **busca**. Quando um recrutador procura candidatos pesquisando termos, no LinkedIn ou num sistema de recrutamento, só aparecem os perfis que contêm esses termos, seja qual for a qualidade da trajetória. A pergunta que guia a auditoria, então, é se os termos usados pelas vagas-alvo aparecem no perfil, nos campos que pesam na busca e com evidência no repertório.

## Regra central: palavra-chave só com evidência

- Uma palavra-chave só pode ser sugerida para o perfil se existir uma entrada no repertório que a sustente, citada pelo ID.
- Termos que o mercado pede mas o repertório não comprova são **lacunas a desenvolver**, e não palavras para enfeitar o perfil.
- O que o perfil afirma e o repertório não registra não é motivo de corte. Separe duas categorias. As **contradições**, quando o perfil contradiz uma entrada ou o campo "Não posso afirmar", são sinalizadas com clareza. As **afirmações não registradas** viram perguntas para a pessoa (ela fez isso mesmo? isso pesa para o alvo?) antes de qualquer sugestão. O que for verdadeiro e relevante fica no perfil e vira prioridade de registro com a skill `carreira-captura`; só o que ela não confirmar, ou o que não ajudar o posicionamento, vira sugestão de corte.
- Antes de sugerir remover qualquer conteúdo, avalie se ele ajuda o posicionamento. Itens relevantes e plausíveis são prioridade de captura, e não de corte.
- Respeite o campo "Não posso afirmar" de cada entrada.
- **Força verbal fiel ao papel.** O verbo de cada sugestão respeita o campo "Meu papel e o papel do time": "participei" ou "apoiei" não viram "led", "drove" ou "spearheaded". Termos de IA só entram quando a entrada fala de IA, mesmo que o posicionamento mire IA; automação comum não é IA.
- Nunca estime números, nunca crie resultados e nunca escreva itens de experiência que o repertório não sustente. Quando falta um número ou uma escala, isso vira lacuna no relatório, com a sugestão de registrar a história com a `carreira-captura`.
- Não use superlativos nem certezas sem base. Escreva com texto fluido e bons conectores, sem frases de efeito.

## 1. Reunir o material

1. Localize e leia o repertório inteiro: posicionamento, dados de base, experiências e histórico de vagas.
2. Obtenha o perfil atual seguindo esta ordem:
   1. **Navegador, como primeira leitura.** Prefira o Claude in Chrome, que abre o Google Chrome da própria pessoa, normalmente já logado no LinkedIn. Se ele não estiver disponível, use outro navegador disponível na sessão e avise que ela talvez precise entrar na conta. Peça o link do perfil se ainda não o tiver. Abra o perfil e as páginas de detalhe de cada seção (`/details/experience/`, `/details/skills/`, `/details/certifications/`, `/details/education/`, `/details/recommendations/`), lendo o texto da página e rolando até o fim de cada uma antes de concluir, porque o LinkedIn carrega as seções aos poucos. Se aparecer tela de login, peça que ela entre na conta no navegador e tente de novo. Se aparecer captcha ou verificação de segurança, ou se a página não carregar depois de duas tentativas, pare, não tente contornar e passe para a opção 2, dizendo à pessoa o que bloqueou. Nunca digite senha nem resolva captcha por ela.
   2. **PDF do perfil mais as seções que ele não traz.** Explique como exportar: no computador, abrir o próprio perfil, clicar no botão "Mais" (ou "Recursos") logo abaixo do nome e escolher "Salvar como PDF". O PDF costuma trazer só as principais competências e deixar de fora a lista completa de competências, as competências associadas a cada experiência, as recomendações, os Destaques e as preferências do Open to Work. Peça essas partes à parte, coladas ou em print, e nunca trate como ausente algo que o PDF simplesmente não exporta.
   3. **Texto colado ou exportação de dados.** Como última opção, ela pode colar o texto de cada seção ou pedir a cópia dos dados nas configurações de privacidade do LinkedIn, que entrega arquivos com cargos, competências e perfil. Avise que essa cópia pode levar de minutos a alguns dias para chegar.

   Em qualquer caminho, se uma seção parecer ausente, confirme com a pessoa antes de tratá-la como inexistente.
3. Precisa ter pelo menos: título (headline), sobre, experiências, competências, formação e, se houver, certificações, recomendações e a seção de destaques.
4. Leia no posicionamento o campo "O que não mostrar no LinkedIn", se existir, e respeite o que estiver ali: empresas, projetos ou temas listados não são sugeridos como experiência. Quando forem a melhor evidência disponível, proponha uma menção genérica, sem o nome, no Sobre. Se a pessoa tomar uma decisão desse tipo durante a auditoria, proponha registrá-la nesse campo.
5. Antes de apontar lacuna de cargo ou de progressão, confirme com a pessoa como os títulos funcionavam na empresa, porque nomes diferentes no repertório e no perfil podem ser o mesmo cargo.
6. Se o posicionamento tiver a linha "Última auditoria do LinkedIn", rode em modo de reauditoria: compare o perfil com os ajustes sugeridos naquela data e entregue o que mudou, o que ficou pendente e o que surgiu de novo, sem refazer o relatório inteiro.

### Idioma do perfil

Siga esta ordem de precedência:

1. Se o posicionamento disser em que idioma o LinkedIn deve ficar, respeite essa escolha e não sugira trocar, mesmo que parte das vagas-alvo esteja em outro idioma.
2. Se não disser, deduza pelo mercado-alvo do posicionamento, pergunte à pessoa e, com a aprovação dela, registre a linha `Idioma do LinkedIn: [idioma]` no posicionamento.

Todas as sugestões de texto saem no idioma definido, e as palavras-chave sempre na grafia em que aparecem nas vagas.

## 2. Ler o mercado a partir das vagas

### Amostra de vagas

A fonte principal são as vagas registradas no repertório. A pessoa também pode colar um lote de vagas só para esta auditoria, sem registrá-las; quanto mais vagas, menos o ranking depende das particularidades de uma empresa e mais ele reflete o mercado. Informe no relatório quantas vagas foram usadas e de onde vieram. Conte cada vaga uma vez, mesmo que apareça no histórico e no lote enviado.

- **0 a 2 vagas** — Avise que a comparação com o mercado é fraca. Liste os termos do posicionamento e das entradas com a origem de cada um, sem porcentagens. Sugira registrar mais vagas. Siga para o passo 3 usando essa lista no lugar do ranking e priorize o alvo principal. Trate a frequência no mercado como desconhecida.
- **3 a 9 vagas** — Calcule o ranking abaixo e sinalize que é indicativo.
- **10 ou mais vagas** — Calcule o ranking abaixo.

### Ranking para três ou mais vagas

Na escolha dos ajustes, dê mais peso às vagas dos últimos três meses e às alinhadas ao posicionamento atual. Preserve a frequência observada no ranking.

1. Liste os termos que podem servir de filtro numa busca: ferramentas, sistemas, metodologias, certificações, setores e competências técnicas da área (por exemplo, "organizational design" em People, "financial modeling" em Finanças, "Kubernetes" em Engenharia).
2. Junte as variações do mesmo termo (sinônimos, siglas e grafias diferentes) e use a forma que mais aparece nas vagas.
3. Calcule com código a porcentagem de cada termo (`100 × vagas com o termo / total de vagas`). Conte o termo uma vez por vaga, mesmo com várias grafias. Ordene por frequência decrescente.
4. Corte do ranking o que não diferencia ninguém numa busca e liste esses termos à parte, como **Cortados**: competências comportamentais genéricas ("communication", "teamwork") e o básico que qualquer profissional da área domina. Quando não estiver claro se um termo é comportamental ou técnico, mantenha no ranking e explique a dúvida.
5. Destaque os **termos específicos**: pouco frequentes na amostra, mas que sinalizam uma exigência forte da vaga quando aparecem. Se a pessoa tiver evidência de algum deles, ele pode virar um diferencial no título.

Não traga palavras-chave de fora das vagas usadas sem dizer de onde vieram.

## 3. Comparar

### Visão geral

- **Coerência com o posicionamento:** o perfil conta a história do alvo principal ou está dividido entre vários caminhos? O que está no "O que não estou buscando" aparece no perfil?
- **Palavras-chave com evidência que faltam:** termos do ranking, comprovados no repertório, que não estão no perfil.
- **Contradições e afirmações não registradas:** separe o que contradiz o repertório do que apenas não está registrado, conforme a regra central. Para as não registradas, transforme o crivo em perguntas à pessoa: foi ela quem fez, a escala está correta, ela conseguiria detalhar isso numa entrevista e isso ajuda no alvo?
- **Lacunas de mercado:** termos frequentes nas vagas sem nenhuma evidência no repertório.

### Título (headline)

O título tem pouco espaço e aparece ao lado do nome nos resultados de busca, então cada termo precisa ser escolhido. Avalie se ele responde, nesta ordem e em blocos separados por barra vertical (|), a três perguntas: qual é o cargo, quais competências sustentam esse cargo e qual é a principal prova ou contribuição da pessoa.

- Os cargos usam a nomenclatura das vagas. Quando o mesmo cargo aparece com nomes diferentes, cada variação relevante entra por inteiro, num bloco próprio.
- As competências são as mais bem colocadas no ranking entre as que a pessoa comprova.
- A prova ou contribuição vem do repertório, e os termos específicos com evidência entram quando existirem.

### Sobre (About)

Avalie se o texto cumpre estes papéis:

1. **Apresentação:** nas primeiras frases, a área, o nível, o tempo de experiência e o tipo de contribuição da pessoa, sem inflar o nível real.
2. **Trajetória:** de dois a quatro blocos que contam fases ou temas da carreira, juntando experiências em vez de listar cargos, com no máximo um resultado concreto por bloco quando ele ajudar a contar a história.
3. **Motivação:** um fechamento sobre o que move a pessoa, apenas se ela tiver falado sobre isso. Motivação não se inventa.
4. **Competências:** os termos do ranking reunidos por tema, ao longo do texto ou numa lista no fim.

O Sobre é narrativo: conta a trajetória e a forma de trabalhar, com texto fluido e bons conectores. Números e listas de resultados ficam nas experiências; evite parágrafos que enfileiram métricas.

### Experiências

Para cada experiência do perfil, verifique:

- **Apresentação da empresa** no início da descrição: o que ela faz, o porte (usuários, clientes, receita, países ou posição em um ranking do setor) e o papel da pessoa ali. É especialmente útil quando a empresa não é conhecida no mercado-alvo. O porte só entra se estiver no repertório; se não estiver, marque como lacuna.
- **Itens com resultado:** cada item abre com o verbo da ação, explica o que foi feito e de que forma, e fecha com um número ou uma escala concreta. Itens que descrevem atribuições em vez de ações ("In charge of", "Tasks included") ou que fecham sem dizer o que mudou ("contributing to the company's success") são sinalizados, apontando a entrada do repertório que tem o resultado quando ela existir.
- **Quando o repertório não tem número**, verifique se ele tem outro tipo de prova, preferindo nesta ordem: a contribuição para um resultado maior, um cliente ou empresa que o mercado-alvo reconhece, ou o porte da empresa. Se nada disso existir, é lacuna.
- **Competências associadas:** até cinco por experiência, do ranking, com evidência naquela experiência, escritas como aparecem nas vagas.

### Estrutura do perfil

Confira de forma enxuta. Os limites e opções do LinkedIn citados abaixo mudam com o tempo: quando houver pesquisa ou navegador, confirme o limite atual antes de recomendá-lo; quando não houver, apresente como referência que pode ter mudado.

- perfil no idioma definido na seção "Idioma do perfil", incluindo os nomes das competências e das formações;
- "Open to" e preferências de vaga coerentes com o posicionamento. Os títulos de cargo do Open to Work só aceitam opções da lista do LinkedIn: sugira a partir dos cargos das vagas, avise quando a amostra for pequena e exclua cargos do "O que não estou buscando";
- campo de Top skills do Sobre (até cinco) preenchido com os termos mais fortes que têm evidência;
- seção de competências preenchida com termos do ranking que têm evidência, cada um associado só às experiências ou formações que o sustentam. Uma competência associada a uma formação indica que foi aprendida ali;
- formação e certificações registradas no repertório. Cursos e programas sem validade ficam em Formação ou em Cursos, e não em Certificações, que pode exigir data de expiração;
- recomendações, de preferência no idioma do perfil (opcional).

## 4. Relatório

Na reauditoria, entregue na conversa apenas o que mudou, o que ficou pendente e as novidades, com as mesmas exigências de evidência para cada sugestão. Na primeira auditoria, entregue o relatório na conversa nesta ordem.

1. **Diagnóstico em três frases:** o quanto o perfil está alinhado ao posicionamento e aparece nas buscas pelos termos das vagas, e o principal ajuste.
2. **Palavras-chave:** informe tamanho e origem da amostra. Com até duas vagas, entregue a lista com origens do passo 2. A partir de três vagas, entregue a tabela `Rank | Termo | % das vagas | Evidência (ID) | Está no perfil?`, com as listas de Cortados e de termos específicos abaixo.
3. **Ajustes prioritários:** no máximo cinco, do maior para o menor impacto, cada um com o que mudar, por que e o ID que sustenta.
4. **Sugestões de texto:** três opções de título com uma recomendada, e uma proposta para o Sobre, construídas só com o repertório e no idioma definido. Abaixo de cada sugestão, mostre o ID e o trecho literal da entrada que sustenta cada afirmação, sem paráfrase; se nenhum trecho sustentar uma afirmação, ela sai da sugestão. Para as experiências, sugira a apresentação da empresa e as competências associadas quando o repertório sustentar.
5. **Contradições e perguntas:** as contradições com o repertório, a corrigir, e uma tabela das afirmações não registradas com a pergunta para cada uma e o peso dela para o alvo.
6. **Lacunas de mercado:** o que as vagas pedem e ela ainda não comprova, com uma ideia concreta de como começar a fechar cada lacuna.
7. **Estrutura do perfil:** os itens da checagem estrutural que estão pendentes.

Todo texto que a pessoa vai copiar para o LinkedIn fica num bloco de código, à parte das explicações.

Recomende mudar o perfil com parcimônia. O perfil deve ser estável e contar uma única história; ajustes pequenos a cada auditoria são melhores do que reescrever tudo.

## 5. Registrar

Com a aprovação dela, grave no repertório, na seção de posicionamento, a linha `Última auditoria do LinkedIn: [data] · [principais ajustes sugeridos]`, e a linha de idioma do LinkedIn se ela tiver sido definida nesta auditoria. Se o repertório estiver no Google Docs, edite sempre o mesmo documento com o conector de edição e confira o texto gravado depois.

Quando a pessoa corrigir um fato durante a auditoria, proponha a edição direta da entrada afetada, sem abrir uma captura completa. Ajuste todos os campos que mencionam o fato (situação, resultado, fonte dos números, "Não posso afirmar" e versão em inglês), grave só com a aprovação dela e confira o texto gravado.