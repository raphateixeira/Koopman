# Koopman — códigos MATLAB

Scripts de estudo, vindos de `~/Pesquisa/ProjetoPowerMPC/Koopman` (2026-10-16) e de `Notas/controle-dados/Codigos/Koopman`
(2026-12-08). Todos são autocontidos (funções locais no fim do arquivo).

| Script | Conteúdo | Apresentação relacionada |
|---|---|---|
| `Koopman01_MotorCC_Bilinear_MPC.m` | motor CC bilinear (Korda & Mezić, 2018, Sec. 8.2): DMDc × Koopman linear (RBF) × bilinear × polinomial na entrada, e MPC (requer Optimization Toolbox) | `Notas/Koopman02KoopmanMPC.qmd` |
| `Koopman02_InversorLCL_EDMD_RBF.m` | inversor trifásico com filtro LCL em $dq$ via EDMD com RBFs e regularização de Tikhonov | ponte com o `InversorTrifasico` (LINCE) |

Os scripts da variedade lenta (EDMD na prática) foram para o repositório [DMD-EDMD](https://github.com/raphateixeira/DMD-EDMD).
