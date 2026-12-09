# Retrospectiva de Reuniões

## Recorte e fontes

- Use a data inicial e a final no fuso do usuário, com ambos os dias incluídos. Um ano informado sem outras datas equivale ao ano inteiro até a data atual, se ainda estiver em andamento. Peça o período se ele não puder ser determinado. Aceite períodos que cruzem anos.
- Se o usuário indicou uma fonte, use-a. Caso contrário, inspecione as ferramentas e conexões que o assistente expõe nesta sessão. Use o mecanismo de descoberta do assistente quando disponível. Procure recursos que listem reuniões por período ou ofereçam transcrições, gravações, resumos e atas. Fireflies, plataformas de videoconferência, repositórios de documentos e outros gravadores só são opções quando acessíveis. Use apenas consultas de leitura.
- Em cada fonte pertinente, filtre pelas datas e pelo escopo solicitados e percorra as páginas disponíveis. Priorize registros com transcrição ou resumo quando duas fontes descrevem o mesmo encontro. Use o calendário e outros registros de metadados como complemento. Use também transcrições, atas, CSV ou outros arquivos fornecidos pelo usuário.
- Se nenhuma fonte útil estiver disponível, peça ao usuário que indique onde estão os registros ou envie arquivos. Se as fontes acessíveis cobrirem escopos possíveis diferentes e a escolha afetar o resultado, pergunte qual recorte usar. Trabalhe com as permissões disponíveis e cite na entrega a fonte de cada conjunto de registros, os limites das consultas e eventuais lacunas.
- Inclua reuniões internas, externas, pessoais, com clientes ou parceiros, de acompanhamento, diagnóstico, diretoria e quaisquer outros tipos cobertos pelo recorte. Reuniões curtas e registros com apenas metadados contam no panorama e na lista. Registre a cobertura no método e mantenha vazios os campos qualitativos quando faltar evidência.
- Use um registro por reunião. Una duplicatas quando houver evidência de que são a mesma gravação ou o mesmo encontro (identificadores, horário, participantes e assunto). Títulos repetidos em dias distintos podem ser encontros recorrentes. Mantenha a versão mais completa e a maior duração documentada nesse encontro. Registre os descartes no CSV.
- Ao combinar fontes, registre a origem de cada reunião em `fonte`. Identifique o contexto principal pela equipe, projeto, cliente, organização ou assunto recorrente, com rótulos consistentes. Quando indeterminado, use exatamente `Sem contexto identificado`. Classifique o tipo de reunião quando houver evidência e use `Não identificado` nos demais casos.

## Análise

1. Prepare a tabela de reuniões antes de escrever as conclusões. Use títulos, participantes, resumo, palavras-chave, itens de ação e transcrição conforme a necessidade. Em `temas`, `palavras` e `conteudos`, use rótulos claros adequados ao material, sem duplicar itens numa reunião e sem impor taxonomia fechada. Unifique sinônimos. Conteúdos podem ser entregas, documentos, ações ou outros resultados concretos discutidos.
2. Marque `sinal_ajuste` como `true` se houver menção explícita a revisão, correção ou retrabalho, `false` se houver material suficiente e nenhuma menção, ou `null` quando insuficiente. Horas somam as durações conhecidas, e a taxa de ajustes considera somente reuniões avaliáveis. Use minutos numéricos ou `null` para duração desconhecida.
3. Escreva um resumo por contexto identificado em `entregas` e `qualidade`. Para entregas, descreva assuntos, decisões e resultados observados. Distinga o realizado do encaminhado. Para qualidade, registre em até 35 palavras um fato sobre o andamento e indique o gargalo somente se documentado. O gráfico usa datas abrangidas pelo período. Ciclo e ajustes são sinais observáveis, e os campos textuais podem ficar vazios.
4. Registre marcos datados e recomendações relacionadas às evidências. Use tendências em `tendencias` quando houver uma previsão anterior pertinente, com status `Confirmada`, `Parcial`, `Inicial` ou `Não apareceu`. Sem uma previsão anterior, use `fora_do_radar` para sinais emergentes. Use `mercado` quando for pertinente e houver comparação válida. Fundamente números externos em fontes consultadas, com ano e link, e forneça o denominador das métricas internas. Listas sem suporte podem ficar vazias.
5. Atualize o método com a origem e a cobertura. Inclua quantos registros entraram, quantos tinham material suficiente para análise e eventuais lacunas ou limites. Escreva a síntese com fatos e números verificados. Use português brasileiro por padrão ou a língua pedida para os textos gerados.

## Cartões compartilháveis

- **Horas de reuniões:** soma das durações registradas, em horas. Quando todas as durações estiverem ausentes, o cartão fica indisponível.
- **Clientes:** conte nomes distintos de clientes identificados pelo papel na reunião. Preencha `clientes` com os nomes normalizados por registro. Distinguir cliente de contexto, equipe, parceiro e fornecedor. Uma reunião interna pode mencionar um cliente sem que ele participe. Use `[]` quando a ausência de clientes estiver estabelecida e `null` se faltarem elementos para determinar. O cartão mostra clientes identificados na base.
- **Assuntos mais falados:** registre em `assuntos_compartilhaveis` rótulos de `temas` seguros para circulação. Use categorias abrangentes, livres de nomes de clientes, pessoas, projetos confidenciais ou informação privada. A página calcula o ranking de até três assuntos pelo número de reuniões em que aparecem.
- **Palavras-chave:** o painel mostra as dez palavras mais frequentes sob os filtros ativos, contando cada palavra uma vez por reunião. A busca aceita termos sem acento. A seleção na nuvem ou no ranking abre a evolução mensal e as reuniões correspondentes. O filtro mensal atua nessa lista de reuniões. Normalize grafias, sinônimos e variações de número. Para o cartão, preencha `palavras_compartilhaveis` com termos de `palavras` seguros para circular. O cartão usa as três palavras aprovadas mais frequentes no período inteiro.
- **Temas em comum:** o benchmark inicial mostra, por tema, quantos contextos distintos o discutiram e a parcela do total de contextos identificados. Conte temas presentes em pelo menos dois contextos. A matriz detalhada fica disponível no relatório. No cartão, use até três temas da lista de assuntos compartilháveis e exiba somente contagens agregadas. Preserve o cálculo com base no período inteiro.
- **Mês com mais reuniões:** conte todas as reuniões consolidadas por mês do calendário. Em empate, informe a quantidade de meses empatados e mostre até quatro no cartão. O ano faz parte do agrupamento.
- **Negócios fechados:** conte acordos únicos com conclusão confirmada no período, como contratos assinados ou aceites inequívocos. Propostas, negociações em andamento e expectativas ficam fora do total. Confirme quando o negócio foi fechado, pois a data em que ele foi mencionado pode ser diferente.
- **Projetos entregues:** conte projetos distintos com entrega final, aceite ou conclusão explicitamente registrados no período. Entregas intermediárias, revisões e múltiplas menções ao mesmo projeto não aumentam o total. Confirme quando a entrega ocorreu.
- Use `resultados.negocios_fechados` e `resultados.projetos_entregues` com um inteiro não negativo quando a análise ou o usuário fornecerem um total sustentado. Use `null` quando não for possível confirmar. Zero representa um total conhecido de zero. Preserve evidência de apuração na conversa quando relevante, citando as reuniões correspondentes de modo conciso. Se faltarem os totais, informe isso no resumo. O usuário pode fornecer os números na conversa ou preenchê-los em **Editar negócios e projetos**. Os ajustes no diálogo duram enquanto o HTML estiver aberto. Para guardar ajustes ao reabrir, preencha o JSON e gere novamente o arquivo.

## Identidade visual opcional

Ao receber um pedido de personalização, use os dados da marca que o usuário forneceu ou materiais de referência que ele indicou. Preencha `meta.marca` com `nome`, `cor_primaria` e `cor_secundaria` (cores em `#RRGGBB`) e `logo` quando houver um arquivo adequado. Embuta o logotipo como URI de dados base64 PNG, JPEG ou WebP. Redimensione ou comprima se a URI ultrapassar 700.000 caracteres. Preserve a proporção e deixe o campo ausente quando não houver ativo fornecido ou aprovado. O painel e o vídeo usam as mesmas informações de marca, com contraste ajustado para manter a leitura. A identidade visual é opcional e as cenas do vídeo permanecem distintas.

No diálogo de compartilhamento, a seleção **Estilo das palavras-chave** oferece Tipografia, Órbita e Pódio. A escolha vale para o cartão PNG e para esse trecho do vídeo.

## Esquema de dados

```json
{
  "meta": {
    "titulo": "Retrospectiva de Reuniões",
    "periodo": "01/01/2026 a 30/06/2026",
    "inicio": "2026-01-01",
    "fim": "2026-06-30",
    "fonte": "Transcrições e atas fornecidas",
    "atualizado_em": "2026-07-01",
    "cobertura": "12 reuniões acessíveis no período, 10 com conteúdo analisável."
  },
  "reunioes": [
    {
      "data": "2026-01-14",
      "contexto": "Projeto Exemplo",
      "tipo": "Acompanhamento",
      "fonte": "Ata fornecida",
      "clientes": ["Cliente Exemplo"],
      "reuniao": "Alinhamento de cronograma",
      "duracao_min": 32,
      "temas": ["Cronograma"],
      "palavras": ["prazos"],
      "conteudos": ["Plano de trabalho"],
      "sinal_ajuste": true,
      "link": null
    }
  ],
  "assuntos_compartilhaveis": ["Cronograma"],
  "palavras_compartilhaveis": ["prazos"],
  "resultados": {"negocios_fechados": null, "projetos_entregues": null},
  "entregas": [{"contexto": "Projeto Exemplo", "perfil": "Coordenação de cronograma", "falado": "Prazos e dependências.", "entregue": "Cronograma revisado."}],
  "qualidade": [{"contexto": "Projeto Exemplo", "gargalo": "", "leitura": "A revisão definiu os próximos prazos."}],
  "tendencias": [],
  "fora_do_radar": [{"titulo": "Planejamento", "texto": "O planejamento ganhou espaço durante o período."}],
  "mercado": [],
  "marcos": [{"data": "2026-01-14", "marco": "Cronograma revisado."}],
  "recomendacoes": [{"n": 1, "titulo": "Revisar prazos periodicamente", "base": "Revisão de 14/01", "para": "Equipe de projeto"}]
}
```

Em `tendencias`, cada item tem `tendencia`, `visto` e `status`. Em `mercado`, cada item tem `indicador`, `mercado`, `fonte`, `link` e `periodo_analisado`. Use links de origem HTTPS quando disponíveis, ou `null` para registro sem link. Ordene reuniões e marcos por data crescente.

## Montagem e entrega

1. Copie `modelo-retrospectiva.html` e substitua somente o conteúdo do bloco `<script type="application/json" id="dados">` pelo JSON serializado. Escape todo `<` como `\u003c` no texto do JSON para preservar o bloco. Valide o JSON e confirme que o HTML externo ao bloco corresponde ao modelo.
2. Confira a renderização, os filtros, os totais, os dados ausentes e a abertura do diálogo de compartilhamento. O conteúdo exportável usa totais, datas do período e rótulos de assuntos e palavras-chave selecionados para compartilhar. Os filtros servem à exploração do painel. O vídeo usa apenas os cartões marcados e a prévia define o cartão do PNG. Os cartões representam o período inteiro.
3. Entregue `retrospectiva-de-reunioes.html`, `reunioes.csv` em UTF-8 e um resumo breve com achados e lacunas. O CSV inclui as colunas do registro de reunião, `situacao` e `motivo`. Use `incluida` nas linhas contabilizadas e acrescente linhas de descarte para duplicatas e outros registros excluídos quando aplicável. Preserve campos vazios e arrays com serialização inequívoca. Proteja valores textuais que poderiam ser interpretados como fórmulas ao abrir em planilha.
