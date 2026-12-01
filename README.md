ï»¿# longcat-avatar

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="48" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>


Avatar falante local do ARCKHÉ: **foto + êÂ¡udio ê¢â â vêÂ­deo com boca sincronizada**, rodando no nosso servidor (NVIDIA GB10, ARM) com o [LongCat-Video-Avatar 1.5](https://huggingface.co/meituan-longcat/LongCat-Video-Avatar-1.5) (Meituan, MIT).

Alternativa local ao estêÂºdio HeyGen: sem crêÂ©dito, sem API, sem fila.

> **Status:** piloto em andamento (16/10/2026). Ainda nêÂ£o medido: tempo por segundo de vêÂ­deo, memêÂ³ria de pico e qualidade comparada ao HeyGen.

## O que este repo traz

O cêÂ³digo do modelo continua no espelho [`linnoff88-dev/LongCat-Video`](https://github.com/linnoff88-dev/LongCat-Video). Aqui fica sêÂ³ a nossa camada:

| Arquivo | Para quêÂª |
|---|---|
| `scripts/baixar_pesos.py` | Baixa sêÂ³ o que o Avatar 1.5 int8 usa (~43 GB em vez de ~158 GB) para `/mnt/hd8t/longcat-weights`. Retoma se cair. |
| `scripts/setup_venv.sh` | Cria `.venv` reaproveitando o PyTorch cu130 do sistema e pêÂµe `compat/` no caminho. |
| `compat/flash_attn*` | Substituto do flash-attn 2/3 via `scaled_dot_product_attention`. O flash-attn 2.7.4 do upstream nêÂ£o tem pacote para ARM + Blackwell. |
| `scripts/avatar.sh` | Roda a geraêÂ§êÂ£o em 1 GPU, com teto de memêÂ³ria (`systemd-run`, padrêÂ£o 90 GB) e log em `saidas/<nome>/`. |

## Uso

```bash
python3 scripts/baixar_pesos.py        # uma vez (~43 GB)
./scripts/setup_venv.sh                # uma vez
./scripts/avatar.sh entradas/exemplo-upstream/entrada.json          # 1 segmento = 3,7 s, 480p
./scripts/avatar.sh minha/entrada.json 5 480p meu-teste             # 5 segmentos ê¢â°Ë 16 s
```

Formato da entrada (caminhos relativos ao json):

```json
{
  "prompt": "descriêÂ§êÂ£o da cena em inglêÂªs",
  "cond_image": "foto.png",
  "cond_audio": {"person1": "fala.mp3"}
}
```

VariêÂ¡veis: `LONGCAT_DIR` (espelho do cêÂ³digo, padrêÂ£o `~/projetos/LongCat-Video`), `LONGCAT_PESOS` (padrêÂ£o `/mnt/hd8t/longcat-weights`), `LONGCAT_MEMORIA` (padrêÂ£o `90G`).

## Pesos usados

| Origem | Partes | Tamanho |
|---|---|---|
| LongCat-Video (base) | tokenizer, text_encoder (UMT5), vae, scheduler | ~23 GB |
| LongCat-Video-Avatar-1.5 | base_model_int8, lora (distill), whisper-large-v3, vocal_separator | ~22 GB |

O DiT base de 54 GB e o Avatar em bf16 (32 GB) nêÂ£o sêÂ£o baixados.

## PrêÂ³ximos passos

1. Rodar o exemplo do upstream e medir tempo e memêÂ³ria.
2. Rodar com foto e voz do Nei e comparar com o HeyGen.
3. Se valer: entrada simples (foto + mp3 + texto PT), vêÂ­deos longos por segmentos, guia PT/EN/ES.

LicenêÂ§a: MIT (a mesma do LongCat-Video).

---

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="32" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>