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

Consulte a [documentação central de monitoramento](https://github.com/ubuntumaker-hto/ubuntumaker-hto.github.io/blob/main/docs/MONITORAMENTO.md) para ver o inventário, o painel Data Studio e as pendências administrativas.

Versão configurada para produção: **0.6.0**.

A integração usa o ID de medição `G-M36REG812P` e Consent Mode básico. O aviso oferece **Aceitar** e **Recusar**. **Preferências de cookies**, ao final da página, permite alterar a decisão. A preferência e o prefixo de cookies são exclusivos desta ferramenta. A revogação bloqueia eventos futuros e remove os cookies de estatísticas da ferramenta.

A ferramenta usa `environment: "production"`. A tag só carrega com consentimento, a página oficial <https://ubuntumaker-hto.github.io/gerador-chaveiro-3d/> (ou seu `index.html`) e ausência de parâmetros de consulta. Ambas as rotas usam a URL canônica e o título **Gerador de Chaveiros 3D - NuRIA Maker**. Prévias e endereços locais ficam fora da coleta.

O módulo envia manualmente uma visualização da página com a URL canônica, sem incluir parâmetros de consulta, conteúdo inserido ou arquivos nessa visualização. O código desativa os sinais do Google e a personalização de anúncios.

A configuração efetiva da Medição otimizada ainda precisa ser conferida no fluxo web do GA4. A configuração esperada mantém a Medição otimizada, os sinais do Google, a personalização de anúncios, a coleta de dados fornecidos pelo usuário e as integrações publicitárias desativados.

Nos testes automatizados, sirva os arquivos pela interceptação de requisições do navegador. Para validar o consentimento no modo de produção simulado, intercepte a origem oficial, a tag e o endpoint do Google. Não envie eventos reais.
