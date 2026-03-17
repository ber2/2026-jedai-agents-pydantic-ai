# Construïm Agents d'IA amb Pydantic AI

Aquest repositori conté el codi i la configuració principal que seguirem durant el taller a la [JEDaI @ InstitutTIC (ITIC BCN)](https://itic.cat).

Per tal de tenir una configuració fluida, recomanem fer un fork d'aquest repositori i seguir les instruccions a la secció de Prerequisits a continuació.

Al cor dels agents d'IA hi ha la necessitat d'interactuar amb un LLM, així que a les instruccions següents tindreu dues opcions:

- Si disposeu d'un dispositiu potent amb GPU, o voleu una experiència completament _gratuïta_, podeu executar el vostre propi LLM via Ollama. Recomanem `qwen3.5:4b`.
- Alternativament, podeu fer servir un model allotjat al núvol via Ollama amb `qwen3.5:cloud`.

Opcionalment, farem servir la plataforma [Logfire](https://logfire-eu.pydantic.dev/) per mostrar què passa quan es fa una crida a un agent de Pydantic. Aquesta plataforma també té un _tier gratuït molt generós_ que és suficient per al propòsit d'aquest projecte.

El taller es presenta com una sèrie d'exercicis seguint un patró [TDD red-green-refactor](https://ca.wikipedia.org/wiki/Desenvolupament_guiat_per_proves). A cada etapa, fareu checkout d'un nou branch amb un conjunt de tests unitaris que fallen, principalment per implementacions de codi que falten. Implementant el codi que falta i fent que els tests passin, podreu avançar. Les solucions estan disponibles en branches separats, així que podeu comprovar el vostre propi treball.

El branch main és el punt de partida. Ja conté codi útil per al taller. Hi ha un script que, donat un arXiv id, descarregarà el PDF del paper corresponent i n'extreurà el text. Es pot cridar de la manera següent:
```bash
uv run arxiv-parser "1706.03762v7"
```

A mesura que avancem en el taller, enriquirem aquest script per obtenir informació estructurada sobre els autors dels papers i les seves afiliacions.

## Prerequisits

### 0. Feu Fork d'aquest Repositori

**IMPORTANT:** Abans de començar, feu un fork d'aquest repositori al vostre compte de GitHub. Això us permet:
- Desar el vostre treball i progrés
- Fer commits sense afectar el repositori original
- Continuar treballant en el projecte després del taller

1. Feu clic al botó "Fork" a la part superior dreta d'aquest repositori
2. Cloneu **el vostre fork** (no el repositori original):

```bash
git clone https://github.com/EL-VOSTRE-USUARI/2026-jedai-agents-pydantic-ai.git
cd 2026-jedai-agents-pydantic-ai
```

### 1. Instal·leu uv

[uv](https://github.com/astral-sh/uv) és un instal·lador i resolutor de paquets Python molt ràpid.

```bash
# macOS/Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"

# O amb pip
pip install uv
```

### 2. Trieu el vostre LLM

Heu de configurar com a mínim una d'aquestes opcions:

#### Opció A: Ollama (Local, Gratuït)

1. Instal·leu Ollama des de [ollama.ai](https://ollama.ai)

2. Descarregueu un model (recomanem qwen3.5:4b, llista actualitzada de models [aquí](https://ollama.com/search)):
```bash
ollama pull qwen3.5:4b
```

#### Opció B: Ollama Cloud

1. Assegureu-vos que teniu Ollama instal·lat

2. Configureu el model al núvol:
```bash
# Feu servir qwen3.5:cloud al fitxer .env
MODEL_NAME=ollama:qwen3.5:cloud
OLLAMA_BASE_URL=http://localhost:11434/v1
```

### 3. Configureu Logfire (Opcional però Recomanat)

Logfire proporciona observabilitat per als vostres agents d'IA.

1. Registreu-vos a [logfire.pydantic.dev](https://logfire.pydantic.dev)
2. Creeu un nou projecte
3. Obtingueu el vostre write token des de la configuració del projecte

### 4. Instal·leu les Dependències de Python

```bash
# Des del directori arrel del repositori
uv sync
```

### 5. Configureu les Variables d'Entorn

Creeu un fitxer `.env` al directori arrel del projecte:

```bash
cp .env.example .env
```

Editeu `.env` i afegiu la vostra configuració:

```bash
# Configuració LLM
# Trieu una de les opcions:

# Opció A: Ollama (local, gratuït)
MODEL_NAME=ollama:qwen3.5:4b
OLLAMA_BASE_URL=http://localhost:11434/v1

# Opció B: Ollama cloud
#MODEL_NAME=ollama:qwen3.5:cloud
#OLLAMA_BASE_URL=http://localhost:11434/v1

# Observabilitat (opcional però recomanat)
# Registreu-vos a: https://logfire.pydantic.dev
#LOGFIRE_TOKEN=el-vostre-logfire-token-aquí
```

### 6. Verifiqueu la Configuració

En aquest punt, hauríeu de poder executar els tests unitaris cridant:

```bash
uv run pytest
```

Si les dependències estan instal·lades, hauríeu de veure uns 20 tests passant, i estareu a punt per començar el taller.

## Flux de Treball amb Git Branches

El taller utilitza diferents branches de git per a transicions fluides entre parts:

- **`main`**: Branch actual - configuració i utilitats
- **`part1-scaffold`**: Inici de la Part 1 - feu checkout aquí quan comenci la Part 1
- **`part1-solution`**: Codi complet de la Part 1 - referència si us encalleu
- **`part2-scaffold`**: Inici de la Part 2 - feu checkout aquí quan comenci la Part 2 (inclou la solució de la Part 1)
- **`part2-solution`**: Implementació completa - demo final

Durant el taller, canviareu de branch segons les instruccions. No us preocupeu per perdre el vostre treball - sempre podeu fer commit dels vostres canvis abans de canviar o fer stash amb `git stash`.

## Inici Ràpid

Un cop la configuració estigui completa, podeu provar la solució completa:

```bash
# Feu checkout de la solució completa
git checkout part2-solution

# Executeu l'eina CLI
uv run arxiv-parser "1706.03762v7"
```

Això descarregarà un paper d'arXiv i n'extreurà dades estructurades d'autors i afiliacions.
