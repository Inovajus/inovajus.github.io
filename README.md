# Curso Servidor + IA

Apresentação animada do curso **"Servidor + IA"** — Ações 1.2 e 1.3 da Frente 1 do Plano de Trabalho 2026 do **INOVAJUS Eixo III**, Justiça Federal no Ceará.

- **Acesse o curso (aluno):** https://inovajus.github.io/
- **Versão do instrutor (editável):** https://inovajus.github.io/editar.html
- **Comparativo de LLMs:** https://inovajus.github.io/comparativo-llms.html
- **MCP e API, sem jargão:** https://inovajus.github.io/mcp-vs-api.html
- **Guia: instalar o Claude Code (Windows e Mac, para leigos):** https://inovajus.github.io/instalar-claude-code.html (fonte: `~/projetos/06-claude-toolkit/guia-instalar-claude-code/guia.html`, gerada por `publicar.py --site`; .docx em `Guia-Instalar-Claude-Code.docx`)
- **Guia: Claude Code no Desktop (aba Code x terminal, para leigos):** https://inovajus.github.io/claude-code-no-desktop.html (fonte: `~/projetos/06-claude-toolkit/guia-claude-code-desktop/guia.html`, gerada por `publicar.py --site`; .docx em `Guia-Claude-Code-no-Desktop.docx`)
- **Guia: os comandos / do Claude Code (122 comandos, com situação no Desktop):** https://inovajus.github.io/comandos-claude-code.html (fonte: `~/projetos/06-claude-toolkit/guia-comandos-claude-code/comandos.json` + `montar.py`, gerada por `publicar.py --site`; .docx em `Guia-Comandos-Claude-Code.docx`)
- **Tutorial — ApoIA no Claude via MCP:** https://inovajus.github.io/tutorial-apoia-mcp.html
- **Tutorial — ApoIA no ChatGPT via MCP:** https://inovajus.github.io/tutorial-apoia-chatgpt.html
- **Tutorial — ApoIA no Antigravity via MCP:** https://inovajus.github.io/tutorial-apoia-antigravity.html
- **Prompt Lab 25/11/2026 (apresentação):** https://inovajus.github.io/prompt-lab/ (instrutor: `prompt-lab/editar.html`; gerada por `publicar.py` no repo do Eixo III)
- **Oficina Eixo III 25/11/2026 (IA generativa com ética e responsabilidade, v2, 30 telas):** https://inovajus.github.io/oficina-eixo-iii/ (fonte: `C:/Users/adm/Downloads/oficina-eixo-iii-v2.html`; PDF das saídas guardadas em `/oficina-eixo-iii/saidas-guardadas.pdf`; não substitui o `/prompt-lab/`)
- **Material de apoio:** `Banco-de-Prompts-Servidor-IA.docx` — banco de prompts para os exercícios.

## Sobre

Deck HTML autocontido (1 arquivo), com animações e modo de apresentação:

- 4 módulos (24h): Fundamentos de IA e Prompt Engineering (6h), Pensamento Crítico e Causal (6h), Prática Forense (10h), Ética, LGPD e Governança (2h), mais o Horizonte (sistemas agênticos).
- Navegação por slide: setas do teclado, botão de avançar, ou rolagem.
- **Pausar a animação:** botão play/pause no canto ou tecla **P** (útil ao apresentar).
- Tela cheia: tecla **F**.

## Regra de publicação: páginas de participante não têm edição

Desde 02/08/2026, **nenhuma página entregue aos participantes pode ter botão de edição de
conteúdo** (Editar / Baixar HTML / Restaurar, `contenteditable`). A barra e o script de edição
foram removidos do arquivo, não apenas ocultados por CSS.

- **Sem edição (participantes):** `index.html`, `tjce/index.html`, `banco-de-prompts.html`,
  `tjce/banco-de-prompts.html`, `comparativo-llms.html`, `material-do-aluno.html`,
  `tjce/material.html`, `ebook-servidor-ia.html` (e o da TJCE), `ementa.html`,
  `tjce/casos-tipo.html`, `preteste.html`, `tjce/preteste.html`, `tutorial-apoia-mcp.html`, `mcp-vs-api.html`, `instalar-claude-code.html`, `claude-code-no-desktop.html`, `comandos-claude-code.html`,
  `tutorial-apoia-chatgpt.html`, `tutorial-apoia-antigravity.html`, `prompt-lab/index.html`,
  e a Biblioteca do Iracema (repositório `iracema-biblioteca-prompts`).
- **Com edição (instrutores):** `editar.html`, `tjce/editar.html`,
  `laboratorio-demonstracoes.html`, `painel-preteste.html`, `resultados-preteste.html`,
  `material-do-instrutor.html`, `guia-metodologico.html`, `guia-rapido-instrutor.html`,
  `prompt-lab/editar.html`.

Ao regerar qualquer página de participante a partir dos geradores (`gen_banco_prompts_html.py`
e afins, em `mira-slides/decks/servidor-mais-ia/`), **conferir e remover a barra de edição
antes do push** — os geradores continuam produzindo a versão editável, que é a de trabalho.

Material institucional de capacitação. Uso interno da Justiça Federal no Ceará.
