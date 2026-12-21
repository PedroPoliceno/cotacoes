# Comparativo de Cotações

Consolida cotações de múltiplos fornecedores (PDF digital, PDF escaneado, imagem, `.xlsx`, `.csv`, `.txt`, `.eml`, `.md`) contra a lista de matérias-primas do comprador e gera uma planilha Excel única, agrupada por produto e ordenada pelo menor custo final — com **fórmulas vivas** e **conferência humana** antes da exportação.

## Por que o desenho é híbrido?

Cotações reais chegam em formatos completamente heterogêneos: PDFs com tabelas desalinhadas, páginas escaneadas e deitadas, planilhas livres, imagens ou corpo de e-mail, com descrições diferentes para o mesmo produto (abreviações, marcas, idiomas).

Um pipeline puramente baseado em regras quebra diante dessa variação de layout. Por outro lado, delegar tudo a um LLM traz um risco inaceitável para compras: **erros silenciosos de conta, conversão de embalagem, câmbio ou associação de produto**.

Por isso o sistema separa rigidamente as responsabilidades:

| Etapa | Responsável | O que faz |
| :--- | :--- | :--- |
| Leitura e extração | **LLM** (`app/extractor.py`, `app/schema.py`) | Lê texto ou imagem e devolve os dados **como aparecem no documento**, além de sugerir o código (`cod`) da lista do comprador. |
| Validação e cálculo | **Regras determinísticas** (`app/pipeline.py`, `app/lista.py`) | Valida totais, aritmética de linha, câmbio, unidade/embalagem, compatibilidade lexical de produto e duplicidades; calcula o custo final sem IA. |
| Conferência | **Usuário** (`static/index.html`) | Revisa alertas, vincula manualmente itens pendentes/bloqueados e ajusta valores antes de exportar. |
| Exportação | **Gerador XLSX** (`app/xlsx_builder.py`) | Gera um bloco por produto com fórmulas auditáveis do Excel (`PREÇO UN`, `VALOR FRETE`, `CUSTO FINAL`) e destaque automático do menor custo. |

---

## Como o sistema trata alucinação

A premissa central do projeto é **preferir deixar um item para conferência manual a aceitar silenciosamente uma extração ou associação errada**. Cada camada abaixo mitiga um modo específico de falha do modelo:

### 1. A IA não faz contas
O schema enviado ao modelo (`COTACAO_TOOL` em `app/schema.py`) pede apenas campos brutos (`quantidade`, `preco_unitario`, `total_linha`, `condicao_pagamento`, `tipo_frete`, `total_documento`, etc.), sempre com `temperature=0`. Conversão para g/mL, preço por unidade base, frete FOB, desconto financeiro de prazo, câmbio e custo final são calculados exclusivamente em código determinístico (`app/pipeline.py`) e exportados como fórmulas vivas no Excel.

### 2. Regras rígidas no prompt e separação entre *dúvida* e *conformidade*
Em `app/extractor.py`, o prompt orienta o modelo a:
- Usar `null` quando um campo não existir no documento (nunca inventar).
- Nunca identificar a compradora (**NEWPROV**) como fornecedora.
- Separar **dúvida de identidade** (`duvida` preenchido → `cod` obrigatoriamente `null`) de **divergência de marca/especificação** (`alerta_conformidade` preenchido → preserva o `cod` quando o produto é o mesmo e sinaliza para revisão).
- Registrar contradições internas do documento (ex.: pagamento conflitante entre cabeçalho e rodapé) no campo `conflito`.

### 3. JSON defensivo e proibição de releitura para "fechar" totais
- `_extrair_json` remove blocos `<think>...</think>` e, se a resposta vier truncada no meio, aproveita apenas os itens completos e adiciona um `aviso_leitura`.
- `_num` e `_normalizar` convertem números formatados como texto (ex.: `"R$ 1.153,10"`, `"5,0000"`, `"1.000"`) e rejeitam itens sem `descricao`, `quantidade`, `preco_unitario` ou `total_linha`.
- Se o JSON vier inválido, o sistema repete a chamada **uma única vez**.
- **Nunca** faz releitura automática para tentar completar totais divergentes: uma segunda extração podia devolver itens já lidos com pequenas variações de descrição e duplicá-los. A divergência vira alerta para conferência humana.

### 4. Conferência aritmética determinística
Em `app/extractor.py` (`_chamar`) e `app/pipeline.py` (`process_doc`):
- **Total do documento**: compara `sum(total_linha)` com `total_documento`; diferenças acima de **R$ 0,05** geram erro `total` e aviso de leitura.
- **Total da linha**: compara `quantidade × preco_unitario` com `total_linha` (tolerância `max(0.02, 0.005 * total_linha)`); divergências geram erro `linha`.
- **Câmbio USD → BRL**: nunca é buscado ou estimado pela IA. É calculado somente a partir do próprio documento (`total_documento_brl / total_documento`). Se uma cotação em dólar não informar o total em R$, `preco_fr` fica `None` e o erro `moeda` é exibido.

### 5. Barreiras contra associação errada de produto
Mesmo quando a IA sugere um `cod`, `process_doc` aplica três filtros antes de aceitar:
1. **Lista fechada**: se `cod` não existir na planilha carregada, é descartado (`cod = None`) com aviso `cod_invalido`.
2. **Bloqueio por dúvida**: se `duvida` estiver preenchido, a associação automática é bloqueada (`cod = None`) com aviso `duvida`.
3. **Barreira lexical conservadora** (`_descricao_compativel_com_mp`): exige que os termos identificadores do produto cadastrado (ignorando palavras genéricas como `agar`, `meio`, `marca` e observações após `-` ou `(`) apareçam na descrição do fornecedor — aceitando apenas variações previstas (`mueller`/`muller`, `uti`/`utic`, `mac conkey`/`macconkey`, `triptico`/`triptona`).
   - Exemplo bloqueado nos testes: `CHROMAGAR ORIENTATION -500g` sugerido como `MP339` (`Agar Mueller Hinton - Conda`) é bloqueado.
   - Exemplo genérico bloqueado: `AGAR -454g` não é assumido automaticamente como `Agar Bacteriológico`.
   - **Tradeoff intencional**: descrições em outro idioma que não contenham os termos do cadastro (como `TRYPTIC SOY AGAR -500g` ou `GN BROTH HAJNA -500g` nas fixtures) também são bloqueadas e ficam para seleção manual em vez de o sistema tentar adivinhar sinônimos silenciosamente.

### 6. Conversão de unidade determinística
Em `conteudo_unidade`:
- Unidades diretas de massa/volume (`KG`, `L`, `LT`, `LTS`, `LITRO`, `LITROS`) são sempre exatas (`1000 g` ou `1000 mL`) — a IA não decide.
- Para frascos/unidades, o tamanho é extraído da própria descrição via regex (ex.: `500G`, `1000g`, `25Kg`).
- O `fator_base` sugerido pela IA é usado apenas como **último recurso** quando não há correspondência inequívoca (evitando erros como dividir preço por KG pelo peso total da embalagem citada na descrição).

### 7. Duplicidade conservadora e falha segura
- **Duplicidades**: `_marcar_duplicidades_mesmo_documento` sinaliza pares suspeitos dentro do **mesmo arquivo** (mesmo `numero_item` ou similaridade Jaccard ≥ 0,88 / `SequenceMatcher` ≥ 0,94), mas **preserva ambas as linhas** para decisão humana. Arquivos diferentes nunca são deduplicados entre si.
- **Lote resiliente**: erro em um arquivo (formato inválido, limite de 20 MB, página sem conteúdo, mais de 5 páginas escaneadas) não derruba o processamento dos demais.
- **Reserva transparente**: para documentos **100% texto**, se o Groq falhar, há fallback opcional para Cloudflare (`CLOUDFLARE_MODEL`) com aviso explícito de que a reserva é mais fraca no casamento com a lista. Documentos com imagem **não** usam o fallback (pois ele não tem visão).

---

## Fluxo do sistema

```mermaid
flowchart TD
    A["Lista de produtos (.xlsx)<br/>Coluna A = COD | Coluna B = NOME"] --> B["ler_lista()<br/>Valida vazios e códigos duplicados"]
    C["Cotações dos fornecedores<br/>PDF, imagem, xlsx, csv, txt, eml, md"] --> D["ler_documento()<br/>Texto ou imagem (até 5 páginas)"]

    D -->|"PDF com >= 80 chars, xlsx, csv, txt"| E["Groq Texto (json_mode=True)<br/>temperature=0"]
    D -->|"PDF escaneado ou imagem<br/>filtra página em branco e endireita deitada"| F["Groq Visão (json_mode=False)<br/>temperature=0"]
    E -.->|"se Groq falhar (opcional)"| G["Reserva Cloudflare<br/>(só texto + aviso explícito)"]

    E --> H["_extrair_json() + _normalizar()<br/>Retry único se JSON inválido<br/>(sem releitura para fechar totais)"]
    F --> H
    G --> H

    B --> I["pipeline.process_all() (sem IA)"]
    H --> I

    I --> J["Validações determinísticas<br/>• Soma das linhas vs. total<br/>• Qtd × unitário vs. linha<br/>• Câmbio USD pelo documento<br/>• Lista fechada + dúvida + barreira lexical<br/>• Unidade/embalagem (conteudo_unidade)<br/>• Duplicidade no mesmo arquivo"]
    J --> K["Tela de conferência (static/index.html)<br/>• Banner [ERRO] para erros<br/>• Coluna Alertas + destaque amarelo<br/>• Edição de MP, QTDE, g/FR, Preço, Frete e Prazo"]
    K --> L["build_xlsx()<br/>Planilha única com fórmulas vivas<br/>(aba Pendências opcional com avisos)"]
```

---

## Tela de conferência

Na interface web, o usuário confere os dados extraídos antes de gerar o Excel:
- **Banner superior**: exibe erros críticos (`[ERRO]`), como divergência de total, linha inconsistente, cotação USD sem total em R$ ou falha de leitura de arquivo.
- **Linhas em branco**: produtos casados sem alerta de conformidade, prontos para exportação.
- **Linhas em amarelo**: produtos casados com alerta iniciando em `Conferir` (ex.: divergência de marca/especificação).
- **Linhas esmaecidas (`— fora —`)**: itens sem código válido ou bloqueados pela barreira lexical/dúvida — podem ser vinculados manualmente pelo seletor **MP** na própria tabela.
- **Edição inline**: `QTDE (g)`, `g/FR`, `Preço FR`, `Frete` e `Prazo (dias)` podem ser ajustados na tela; o `POST /api/export` recalcula tudo com os valores revisados.
- **Aba `Pendências` opcional**: ao marcar **Incluir aba Pendências**, os avisos de produto e conferência são exportados em uma segunda aba do `.xlsx`.

![Tela de conferência do Comparativo de Cotações](docs/tela-conferencia.png)

> *Prévia gerada a partir de `static/index.html` com os dados offline de `tests/fixtures.py` processados por `pipeline.process_all()` (incluindo o caso de `alerta_conformidade` de `tests/test_core.py`).*

---

## Como rodar

1. Copie `.env.example` para `.env` e preencha `GROQ_API_KEY` (confira o ID atual de visão em `console.groq.com/docs/vision`).
   - Opcional (reserva só para documentos com texto): preencha `CLOUDFLARE_API_KEY` e `ACCOUNT_ID`.
   - Opcional (se alguma página deitada sair invertida): ajuste `ROTACAO_PAGINA_DEITADA` (`-90` ou `90`).
2. Suba a aplicação:
   - **Docker**:
     ```bash
     docker build -t cotacoes . && docker run -p 8000:8000 --env-file .env cotacoes
     ```
   - **Docker Compose**:
     ```bash
     docker compose up --build
     ```
   - **Sem Docker**:
     ```bash
     pip install -r requirements.txt
     uvicorn app.main:app --port 8000 --env-file .env
     ```
3. Abra `http://localhost:8000` (o `.env` fica fora do Git e da imagem Docker).

### Testes offline (sem API e sem internet)

```bash
python -m unittest tests.test_core -v
python -m unittest tests.test_extractor -v
```

---

## Planilha gerada (`comparativo_cotacoes.xlsx`)

- Um bloco por produto (`COD`), ordenado pelo menor **custo final** primeiro (linha verde via formatação condicional `MIN(...)`).
- Parâmetros editáveis no topo da aba `Comparativo`:
  - `B1`: rendimento diário (padrão `0,05%` ao dia).
  - `B2`: estimativa de frete FOB (padrão `5,0%` do preço unitário).
- Fórmulas vivas em cada linha `r`:
  - `PREÇO UN` (`H`): `=G{r}/E{r}`
  - `VALOR FRETE` (`M`): `=IF(L{r}="FOB",H{r}*$B$2,0)`
  - `CUSTO FINAL` (`O`): `=K{r}+M{r}-(K{r}*$B$1*N{r})`
- Aba opcional `Pendências`: inclui apenas avisos (`nivel == "aviso"`). Erros operacionais ficam somente na interface.

---

## Estrutura do projeto

- `app/main.py`: API FastAPI (`POST /api/process`, `POST /api/export`) e arquivos estáticos.
- `app/extractor.py`: leitura de arquivos (texto, PDF escaneado com filtro de página em branco e rotação), chamadas Groq/Cloudflare, parsing e validação do JSON.
- `app/schema.py`: schema estruturado (`COTACAO_TOOL`) dos campos extraídos pela IA.
- `app/lista.py`: leitura e validação da planilha de produtos do comprador.
- `app/pipeline.py`: parsers de prazo/frete/embalagem, barreiras anti-alucinação, detecção de duplicidade e cálculo determinístico do custo final.
- `app/xlsx_builder.py`: montagem da planilha única com fórmulas vivas e aba opcional de pendências.
- `static/index.html`: interface web de upload, conferência e exportação.
- `tests/`: fixtures e testes offline do núcleo determinístico (`test_core.py`) e do extrator (`test_extractor.py`).
