# Gerador de Chaveiros 3D — NuRIA Maker

Versão `v0.6.0`.

## Criar o próprio chaveiro

O gerador 3D agora oferece acesso direto aos dois geradores SVG do NuRIA:

### Chaveiros com nome

```text
https://ubuntumaker-hto.github.io/keychain-generator/
```

### Chaveiros com emoji

```text
https://ubuntumaker-hto.github.io/keychain-emoji-generator/
```

O fluxo para o estudante fica:

```text
Criar meu nome / Criar meu emoji
→ gerar o SVG
→ baixar o SVG
→ voltar ao Gerador de Chaveiros 3D
→ Escolher SVG
→ gerar STL
```

Os dois links aparecem:

- no painel principal;
- dentro da janela **Exemplos**.

Os geradores abrem em nova aba, preservando o trabalho atual no gerador 3D.

## Exemplos

A biblioteca continua enxuta e curada:

```text
Todos | Nomes | Emojis
```

## Padrões atuais

```text
Nomes: 50 mm
Emojis: 40 mm
Base: 1,5 mm
Relevo: 0,5 mm
```

## Teste local

```bash
cd gerador-chaveiro-3d-v0.5.5
python3 -m http.server 8007 > servidor.log 2>&1 &
```

Teste recomendado:

1. clique em **Criar meu nome**;
2. confirme abertura do gerador de nomes em nova aba;
3. clique em **Criar meu emoji**;
4. confirme abertura do gerador de emojis em nova aba;
5. gere um SVG em qualquer um deles e carregue em **Escolher SVG**.

## Google Analytics 4

Versão experimental: **0.6.0**.

A integração usa a propriedade `G-M36REG812P` e Consent Mode básico. O aviso oferece **Aceitar** e **Recusar**. **Preferências de cookies**, ao final da página, permite alterar a decisão. A preferência e o prefixo de cookies são exclusivos desta ferramenta. A revogação bloqueia eventos futuros e remove os cookies de estatísticas da ferramenta.

A branch `ubuntumaker-teste` usa `environment: "test"`: o aviso funciona sem carregar a tag. Uma eventual ativação em produção exige consentimento, a página oficial <https://ubuntumaker-hto.github.io/gerador-chaveiro-3d/> (ou seu `index.html`) e ausência de parâmetros de consulta. Ambas as rotas usam a URL canônica e o título **Gerador de Chaveiros 3D - NuRIA Maker**. Prévias e endereços locais ficam fora da coleta.

O módulo envia somente a visualização da página, sem parâmetros de URL, conteúdo inserido ou arquivos. Os sinais do Google e a personalização de anúncios estão desativados no código. Antes de ativar em produção, confirme no painel do GA4 que Medição otimizada, recursos publicitários e coleta de dados fornecidos pelo usuário estão desativados.

Nos testes automatizados, sirva os arquivos pela interceptação de requisições do navegador. Para validar o consentimento no modo de produção simulado, intercepte a origem oficial, a tag e o endpoint do Google. Não envie eventos reais.
