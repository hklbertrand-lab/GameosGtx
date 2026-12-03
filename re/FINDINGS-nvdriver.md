# Recoupement avec QuixiAI/nvdriver — ce que ça change

[nvdriver](https://github.com/QuixiAI/nvdriver) est une réécriture en Rust du pilote
noyau NVIDIA (remplace `nvidia.ko`, userspace NVIDIA inchangé). Lecture des sources
`master` (falcon_boot, falcon_imem, falcon_ls_start, acr_*, firmware_*,
pmu_task_stack, pmu_fbq, gpu_arch, docs/PARITY_AND_UNLOCKS).

## Verdict stratégique : pas de raccourci
**nvdriver ne contourne pas le micrologiciel signé — il en dépend.**
- `firmware_pack.rs` : les images sont **extraites du pilote 580 installé de l'utilisateur**
  (`tools/extract_gv100_firmware.py`), « stored bytes exactly as the original object carries them ».
- C'est l'**ACR HS du GPU qui authentifie** ; le code hôte ne forge ni ne valide la signature
  (`firmware_signature.rs` : « does not validate … does not authenticate »).
- Le PMU exécute donc **le firmware signé de NVIDIA** ; la pile PMU Rust (`pmu_task_stack.rs`)
  ne le remplace pas, elle **dialogue** avec le PMU via des files.
- Tout est **GV100 uniquement** : `gpu_arch.rs` rejette tout sauf `architecture: 0x14`
  (Pascal 0x13 → `NOT_SUPPORTED`). Les HAL Pascal sont de l'échafaudage non testé.

→ Pour notre 1080 Ti : l'extraction du firmware PMU **reste nécessaire**. nvdriver n'est
qu'une seconde source des **mêmes** images, et seulement pour le V100.

## Ce que ça corrige dans NOTRE lecture des captures
Les constantes de `pmu_fbq.rs` (vérifiées dans leur code) montrent qu'on avait **mal
interprété** plusieurs registres :

| Registre (offset bloc PMU) | Notre lecture (fausse) | Réalité (nvdriver) |
|---|---|---|
| `0x4c8`/`0x4cc` | files de commande | **MSGQ** : file de messages **PMU → hôte** (`MSGQ_HEAD/TAIL` = 0x10a4c8/0x10a4cc). Le PMU qui **répond**, pas l'hôte qui commande. |
| `0x800`/`0x804` | — (pas remarqués) | **vraies files de commande** : `HPQ_HEAD` 0x10a800 / `LPQ_HEAD` 0x10a804 |
| `DMEMC0`/`DMEMD0` (0x1e0/0x1e4) | canal de commande reclock | **descripteurs de boot uniquement**, pas les commandes de perf |
| `0x180`/`0x184` | MAILBOX0/1 | probablement **IMEM PIO** (chargement bootloader) : contrôle `(port+0x18)*0x10` = 0x180, data +4, tag 0x188 |

**Conséquence importante** : le **corps** des commandes de reclock n'est pas en MMIO —
il est écrit dans une **surface en mémoire vidéo** (éléments de 0x800 o, surface aux
offsets 0x200/0x8200). L'hôte ne fait que sonner la cloche en écrivant la tête
`0x10a800`. Donc notre `mmiotrace` **ne contient pas** le contenu des commandes de
reclock, seulement le doorbell. Nos 17 367 accès PMU en S11 étaient surtout du trafic
MSGQ (le PMU qui rend compte), pas des commandes.

## Clés de décodage utiles (depuis leur code)
- En-tête d'élément commande (0x14 o) : index u32, unit, size, flags, séquence ;
  payload à +0x14. Réponse = élément 0x40 o.
- `PmuLoadRpc` : UNIT_CLK 0x07, UNIT_PERF 0x09, UNIT_THERM 0x0d ; FUNC_CLK_LOAD 0x02,
  FUNC_PERF_LOAD 0x04. La commande « set performance level » passe par le
  **BOARDOBJ_GRP_CMD** générique (corps dans pmu_pmgr/pmu_volt/clock, non lu).

## Ce qu'on en fait
1. **Garder le cap sur l'extraction du firmware** (pas de raccourci), mais c'est désormais
   secondaire.
2. **Recapturer en ciblant les bons registres** : surveiller `0x800`/`0x804` (doorbell
   commande) et la surface FB associée, pas `0x4c8`/`0x4cc`. Le contenu des commandes
   étant en FB, il faudra tracer aussi les surfaces (hors mmiotrace classique).
3. On est, nous, le **« physical silicon test » Pascal** qui manque à nvdriver : nos
   relevés réels sur GP102 ont de la valeur pour ce projet, pas l'inverse.

> À revérifier sur la machine (éteinte au moment de l'analyse, 2026-11-30) : présence et
> sens des accès `0x800`/`0x804`, `0x180`/`0x184` dans `analysis2/falcon-accesses.txt`.

## Point de situation — 2026-12-03 (re-check du dépôt)

Dépôt **très actif** (commits datés du jour), mais **rien qui change notre situation sur la 1080 Ti**.

**Nouveau côté Pascal — mais au stade bring-up, pas reclocking :**
- Dossier complet `docs/pascal-validation-2026-12-03/`, testé sur **P100 (GP100)** et **P104 (GP104)**, pas sur le GP102 de la 1080 Ti.
- La création de contexte CUDA **échoue toujours** (codes 401 / 801 / 803, timeout du contexte primaire à 30 s) ; blocages sur le mapping USERD et l'alloc copy-engine (`RM status 0x40`/`0x56`).
- Le **GP102** n'a reçu que des briques rmapi isolées (commits du jour) : `0xc0b5 PASCAL_DMA_COPY_A` + routage CE sur GP102, map USERD ChID 0, admission des classes 3D/2D — de la plomberie, pas un chemin fonctionnel.

**Reclocking / PMU : toujours GV100 uniquement.**
- README : overclock HBM2 (1107 MHz) + boost P0 restent réservés au **V100**.
- Commit du jour `gv100: live board power from the PMU` → chemin PMU puissance/fréquence encore **GV100-only**.
- `clock_adapter.c` : aucune mention Pascal/reclock/pstate.

**Conclusion inchangée : pas de raccourci.** Ils ont *commencé* le bring-up Pascal cette semaine et le GP102 est nommé dans leurs correctifs → re-checker dans quelques semaines. Jalon à surveiller : **un contexte CUDA qui passe sur GP104/GP102** ; c'est seulement après que la question du PMU (donc du reclock) redeviendra d'actualité pour notre carte.
