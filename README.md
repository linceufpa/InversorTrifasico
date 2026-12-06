# InversorTrifasico

Modelagem, identificação e controle de um inversor trifásico na plataforma LAUNCHXL-F28379D —
Prof. Dr. Raphael Teixeira (UFPA, Campus de Tucuruí). Site: <https://raphateixeira.github.io/InversorTrifasico/>.

Até 2026-12-03 chamava-se `ConversoresPotencia`. Reúne, desde 2026-10-25, os antigos repositórios `ControleBuck`, `ControleInversor3f`, `ControleVSI` e
`MicroGrids` e a parte de conversor Buck e inversor trifásico do `ProjetosCCS`, com o histórico de commits
de cada um. As notas de microrredes (ex-`MicroGrids`) saíram em 2026-11-20 para o repositório privado
`Microrrede` (`Fundamentos/`), hoje `linceufpa/MicroRede`, do [LINCE](https://linceufpa.github.io/Projetos/).
`Buck/` saiu em 2026-11-25, com histórico, para o repositório [`ConversoresCCCC`](https://raphateixeira.github.io/ConversoresCCCC/).
O `DFIG/` saiu em 2026-12-03 (ficou como ideia de artigo, fora daqui).

| Pasta | Conteúdo | Origem |
|---|---|---|
| `InversorTrifasico/00Bancada/`, `InversorTrifasico/PlanoIC03/` | hardware, carga RL, modelagem; plano da IC (Alessandra) | ControleInversor3f |
| `InversorTrifasico/SimulacoesMatlab/` | simulações MATLAB/Simulink, etapas VSI01–VSI09 | ControleVSI |
| `InversorTrifasico/01MalhaAberta/` … `05FCSAdaptativoRLS/` | uma pasta por etapa de ensaio: `firmware/` (CCS), `dados/`, `apresentacoes/` | ProjetosCCS |

- Tema `TemaRTx.scss` compartilhado (raphateixeira/.github), não versionado; extensão de slides Nova em `_extensions/nova/`.
- `scripts/empacota_projetos.py` (pre-render) gera `downloads/<Projeto>.zip` de cada projeto do CCS (`InversorTrifasico/*/firmware/*`).
- *Workspaces* do Code Composer Studio: `InversorTrifasico/` (abrir com *File → Open Folder*, importar os projetos e fazer Clean + Rebuild).
- PDFs de terceiros ficam só na máquina local (gitignorados).

```bash
sh ../.github/scripts/atualizar-tema.sh   # baixa o tema
quarto preview
```
