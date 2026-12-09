
# Retrospectiva de Reuniões

Gera um painel HTML interativo, um CSV e um resumo a partir de reuniões de qualquer tipo. O painel mantém as 11 seções da retrospectiva e permite buscar palavras-chave, explorar a frequência por mês e ver as reuniões que mencionaram cada termo e inclui um comparativo agregado de temas e exporta até oito destaques animados, em vídeo ou PNG, nos formatos Story (9:16) e Quadrado (1:1).

## Começar

> Gere uma retrospectiva das minhas reuniões de 1 a 30 de novembro de 2026. Use os registros de reuniões aos quais você já tem acesso.

A skill usa as conexões que o assistente consegue acessar. Exemplos incluem gravadores de reuniões, transcrições armazenadas e pastas de atas. Você também pode indicar uma fonte ou anexar transcrições, atas e um CSV. Calendários podem contribuir com data, título e outras informações disponíveis, mas a análise de assuntos e resultados depende de conteúdo da reunião.

Cada pessoa usa as permissões da própria conta. Quando o assistente não expõe uma lista de conexões, a skill trabalha com as ferramentas que ele disponibiliza ou com arquivos anexados.

## Instalar

- **Claude na web, Desktop ou Cowork.** Envie o ZIP da skill em Plugins → Add → Upload plugin. Em interfaces que ainda usam Customize → Skills, use a opção de envio de skill. A disponibilidade depende das configurações da conta. [Instruções do Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude)
- **Claude Code.** Adicione este repositório com `/plugin marketplace add alugoideias/retrospectiva` e instale com `/plugin install retrospectiva-de-reunioes@retrospectiva-reunioes`. [Gerenciar plugins no Claude Code](https://code.claude.com/docs/en/plugins/install)
- **ChatGPT e Codex.** O repositório contém o marketplace e o manifesto do plugin. No Codex, adicione o repositório como marketplace. No ChatGPT gerenciado, um administrador pode importar o marketplace pelo console do workspace. [Pacotes de plugins](https://developers.openai.com/plugins/build/plugins) · [Importação pelo GitHub](https://help.openai.com/en/articles/20001504-importing-and-syncing-plugin-marketplaces-from-github)
- **Outros assistentes.** Em ferramentas compatíveis com Agent Skills, use a pasta `plugins/retrospectiva-de-reunioes/skills/retrospectiva-de-reunioes`. Você também pode fornecer `SKILL.md`, `references/fluxo.md` e `references/modelo-retrospectiva.html` a um assistente capaz de ler e gerar arquivos. [Especificação Agent Skills](https://agentskills.io/specification)

Para gerar o ZIP de instalação do Claude a partir do repositório, execute na raiz do checkout:

~~~sh
python -m zipfile -c retrospectiva-skill-claude.zip plugins/retrospectiva-de-reunioes/skills/retrospectiva-de-reunioes
~~~

Os provedores disponíveis variam de acordo com o assistente. Se você usar Fireflies, pode instalá-lo pelo conector oficial ou pelo MCP recomendado pelo provedor. A skill também trabalha com outras fontes de reuniões. [Guia oficial do Fireflies](https://guide.fireflies.ai/articles/3039542843-learn-about-the-fireflies-mcp-server-connect-your-ai-tool)

## Compartilhar

O cartão de palavras-chave tem três estilos: Tipografia, Órbita e Pódio. Cada tipo de cartão tem composição e entrada próprias. Se solicitado, o painel e os cartões podem usar nome, logotipo e paleta da marca.

Abra o relatório HTML em um navegador. Escolha os cartões em **Compartilhar retrospectiva**. O PNG corresponde à prévia e o vídeo inclui os cartões marcados, com três segundos por cartão. A exportação de vídeo usa os formatos suportados pelo navegador. Registre negócios fechados e projetos entregues no relatório ou preencha os totais no menu de compartilhamento.

## Exportação de vídeo

Em navegadores com codificação de vídeo via WebCodecs, o painel renderiza o vídeo a 30 quadros por segundo. Em navegadores sem suporte, usa a gravação em tempo real oferecida pelo próprio navegador. O HTML inclui as versões originais de [mp4-muxer 5.2.2](https://www.npmjs.com/package/mp4-muxer/v/5.2.2) e [webm-muxer 5.1.4](https://www.npmjs.com/package/webm-muxer/v/5.1.4), com suas licenças MIT. A exportação funciona dentro do navegador e os arquivos são salvos no dispositivo.
