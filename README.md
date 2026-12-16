# structural-hybrid-kelly

Codice di ricerca della tesi di laurea triennale in Informatica per il Management (Università di Bologna, A.A. 2025/2026, relatore Prof. Marco Roccetti):

**Dalla rovina alla ricalibrazione: una verifica di KellyBench con il framework Structural-Hybrid**, di Federico Malservigi.

Il lavoro è concluso: la tesi è stata discussa e la repository è nello stato finale.

| | |
|---|---|
| Tesi (PDF) | [`thesis/malservigi_federico_tesi.pdf`](thesis/malservigi_federico_tesi.pdf) |
| Presentazione della discussione | [`thesis/federico.malservigi.presentazione.tesi.pdf`](thesis/federico.malservigi.presentazione.tesi.pdf) |
| Sorgente della tesi | [`thesis/TESI_kellybench.md`](thesis/TESI_kellybench.md) (il PDF si ricostruisce con `scripts/build_tesi_latex.py`, vedi [La tesi](#la-tesi)) |
| Script della tesi | `scripts/us_c41_*.py` … `us_c51_*.py`, vedi [La tesi finale: KellyBench](#la-tesi-finale-kellybench) |

KellyBench (Grady et al., 2026) fa scommettere agenti basati su modelli linguistici su un'intera stagione di Premier League, e quasi tutti perdono capitale. La tesi rifà la prova con un agente che decide sempre secondo la regola, un modello Elo-Davidson che punta il Kelly pieno, e gli aggiunge il framework Structural-Hybrid: un supervisore che dà l'allarme quando gli errori recenti del modello rispetto al mercato peggiorano, e un ricalibratore che con la scomposizione di Blinder-Oaxaca distingue un errore nei dati da un errore strutturale e, nel secondo caso, ristima il modello. Le 21 stagioni dal 2003-04 al 2023-24 si giocano ciascuna calibrando solo sulle stagioni precedenti.

## Storia del progetto

Prima della tesi finale il progetto ha seguito un impianto più ampio, che resta nel codice e nei risultati ed è descritto nel resto di questo README. La sua tesi è [`thesis/TESI.md`](thesis/TESI.md), una versione precedente non discussa. Il criterio di Kelly vi è studiato in forma analitica e simulata e applicato alle partite di
Premier League (divisione E0, stagioni dal 1993-94 al 2023-24) con quote B365 pre-partita.

L'impianto segue lo schema del relatore e ha tre moduli:
- **Modulo 1, il lavoratore**: il modello previsivo walk-forward, che propone la puntata. È un Elo-Davidson; Dixon-Coles è il secondo modello.
- **Modulo 2, il supervisore**: monitora i residui δ = ln p̂ − ln q con l'ANOVA sulla media e l'ANOVA sulla dispersione (il test di Brown-Forsythe) e dà l'allarme.
- **Modulo 3, il ricalibratore**: con la scomposizione di Oaxaca-Blinder distingue un errore nei dati da un degrado strutturale e ne ricava la frazione di Kelly λ.

Nel codice il nome è storico: `shk.model.module2` contiene Oaxaca-Blinder. Lo schema è l'agente C3 (`shk.model.agent_c`).

In quella versione lo schema definitivo è l'agente `F` di `shk.model.main_version`: allarme contro la stagione di calibrazione, soglie per stagione, diagnosi di Oaxaca-Blinder a due termini, e una puntata che dipende solo dalla diagnosi del giorno (0,25 del Kelly senza allarme, 0,19 dopo un errore nei dati, 0,10 dopo un errore strutturale, ogni riduzione finché dura l'allarme). Le versioni precedenti restano come varianti: le prime (C3, C3_stop, C3_and, C3_ref) e `M`, che dopo un errore strutturale non punta più fino a fine stagione ed è stata la versione principale fino al 2026-11-20.

Lo schema si confronta in backtest appaiati con lo stesso lavoratore senza supervisore: Kelly pieno (A) e quarto di Kelly (B_0.25). Il lavoratore può anche scegliere l'esito con tre regole (R1, R2, R3). Gli agenti di confronto usati nelle prime fasi del progetto (C0, C1, C2, D con ADWIN e Page-Hinkley, la puntata minima E, B_0.10) e la calibrazione che ha scritto i file congelati non fanno parte di questa versione.

L'esperimento con un modello linguistico come lavoratore (DeepSeek) è sul branch `llm-deepseek` e non fa parte della tesi.

Pacchetto importabile: `shk` (in `src/shk/`). Esperimenti: uno script per analisi in `scripts/`, che scrive
`results/<nome>.csv` e, quando c'è, la figura `thesis/figures/<nome>.png`. L'elenco è in [Script e risultati](#script-e-risultati).

## Installazione

Serve Python ≥ 3.11; il venv di riferimento è Python 3.12.7. Dalla radice del repository:

```bash
python -m venv .venv
.venv/Scripts/python.exe -m pip install -e ".[dev]"
```

Su Linux e macOS l'interprete è `.venv/bin/python`. `pyproject.toml` non vincola le versioni
(scelta di progetto): le versioni effettive con cui sono stati prodotti i risultati sono in
`results/environment.txt`. Tutti i comandi si lanciano dalla radice con l'interprete del venv.

## Dati grezzi

Un CSV per stagione della divisione E0 di [football-data.co.uk](https://www.football-data.co.uk/englandm.php), salvato come
`data/raw/E0/<YYYY-YY>.csv` (per esempio `data/raw/E0/1993-94.csv`, …, `data/raw/E0/2023-24.csv`: 31 file).
Il file della stagione 2023-24 si scarica, per esempio, da `https://www.football-data.co.uk/mmz4281/2324/E0.csv`.
I CSV non sono versionati. È versionato il loro manifesto SHA256, `data/raw/E0/MANIFEST.sha256`, che si verifica così:

```bash
.venv/Scripts/python.exe scripts/verify_raw_data.py
```

L'esito, file per file, è in `build/reproduce/verify_raw_data.txt`. Lo script termina con
codice 1 se un file manca, è diverso o non è nel manifesto. football-data.co.uk può aggiornare
i propri file: una differenza va controllata prima di rigenerare i risultati.

## Test

```bash
.venv/Scripts/python.exe -m pytest                         # suite veloce (i test slow sono esclusi da addopts)
.venv/Scripts/python.exe -m pytest -m slow                 # solo i test lenti
.venv/Scripts/python.exe -m pytest -m "slow or not slow"   # tutti
```

I test sui dati reali si saltano, con il motivo, se `data/raw/E0/` non contiene CSV. Quelli
che confrontano i risultati versionati girano anche senza dati.
La suite veloce dura circa 6 minuti con i dati.
Due controlli di `tests/test_us_c3_1_acceptance.py` si saltano da quando il test set è sbloccato.

## Esecutore unico

`scripts/reproduce_all.py` esegue gli script nell'ordine delle dipendenze. Poi confronta
ogni CSV di `results/` e i file congelati di `config/` con `results/MANIFEST.sha256`.

```bash
.venv/Scripts/python.exe scripts/reproduce_all.py --list                  # elenco dei passi in build/reproduce/steps.txt
.venv/Scripts/python.exe scripts/reproduce_all.py --group elo             # catena Elo, dalle simulazioni al test
.venv/Scripts/python.exe scripts/reproduce_all.py --group dixon_coles     # Dixon-Coles: modello ed esecuzione congelata
.venv/Scripts/python.exe scripts/reproduce_all.py --group elo --skip-slow # senza i passi lenti
```

Il run completo dura diverse ore e si fa per gruppi (`elo`, poi `dixon_coles`).
- `--skip-slow` salta i passi che durano più di una decina di minuti.
- L'esito è in `build/reproduce/report_<gruppi>.txt`, con un file di uscita per passo in `build/reproduce/logs/`.
- Lo script termina con codice 1 se un passo fallisce o un file non coincide.

Dettagli:
- **File congelati.** `config/frozen_params.toml` e `config/frozen_params_dc.toml` sono dati d'ingresso: si verifica solo il loro SHA256. La calibrazione che li ha scritti non fa parte di questa versione.
- **Il 2023-24 non si riesegue.** Gli script delle esecuzioni sul test set sono solo verificati, perché il test set si esegue una volta.
- **Un file non si riproduce byte per byte**, per una ragione nota: `us_c3_1_data_coverage.csv`, a cui con il test sbloccato lo script aggiunge le righe del 2023-24, che la regola `drop_seasons` del manifesto toglie.
- **Uscite per seed.** Quelle delle esecuzioni lunghe sono in `results/raw/`, non versionate.
- **File normalizzati dopo il run.** reproduce_all riscrive i file in `results/`. Dopo un run i file normalizzati
  risultano modificati per git, solo nelle parti escluse dal confronto: si ripristinano con `git checkout -- <file>`.

`--write-manifest` riscrive `results/MANIFEST.sha256` e `results/environment.txt` dai file presenti: va usato solo dopo un run accettato.

## Script e risultati

Per ogni script di `scripts/`: il file che produce in `results/` (con la figura omonima in `thesis/figures/`, quando c'è) e il suo contenuto, nell'ordine in cui li esegue `reproduce_all.py`.

| Script | Risultati in `results/` | Contenuto |
|---|---|---|
| `us_c1_1_growth_vs_lambda.py` | `us_c1_1_growth_vs_lambda.csv` | Crescita e varianza del bankroll al variare della frazione di Kelly λ, con p e quota noti |
| `us_c1_2_estimation_error.py` | `us_c1_2_estimation_error.csv` | Effetto dell'errore di stima di p̂ su frazione e crescita; λ* contro quarto di Kelly |
| `us_c2_anova_autocorrelation.py` | `us_c2_anova_autocorrelation.csv` | Falso rigetto dell'ANOVA su serie AR(1), soglia nominale e calibrata col block bootstrap |
| `us_c3_1_data_coverage.py` | `us_c3_1_data_coverage.csv` | Copertura per stagione di risultati e quote dei bookmaker |
| `us_c3_2_devig_divergence.py` | `us_c3_2_devig_divergence.csv` | Divergenza fra metodi di de-vigging per fascia di quota |
| `us_c4_1_elo_walkforward.py` | `us_c4_1_elo_walkforward.csv` | Calibrazione dell'Elo sul training e previsioni walk-forward |
| `us_c4_2_g_hat.py` | `us_c4_2_g_hat.csv` | ĝ del modello contro il mercato, per serie, metodo e stagione |
| `us_c4_2b_g_hat_inference.py` | `us_c4_2b_g_hat_inference.csv` | Inferenza su ĝ: intervalli, placebo, finestre, fasce di quota, copertura |
| `us_c4_3_calibration.py` | `us_c4_3_calibration.csv` | Calibrazione del Modulo 1: reliability, Brier, Platt e isotonica |
| `us_c5_2_daily_z_test.py` | `us_c5_2_daily_z_test.csv` | Z-test per matchday con soglia nominale e calibrata |
| `us_c6_2_paired_backtest.py` | `us_c6_2_paired_backtest.csv` | Backtest appaiato degli agenti A e B_0.25, con e senza floor |
| `us_c6_3_floor_synthetic.py` | `us_c6_3_floor_synthetic.csv` | Floor sul calendario sintetico: rovina, soglie e tempi di rovina |
| `us_c6_3_floor_real_config.py` | `us_c6_3_floor_real_config.csv` | Floor nella configurazione reale, con esiti estratti dalle probabilità di mercato |
| `us_c6_4_heteroskedasticity.py` | `us_c6_4_heteroskedasticity.csv` | Breusch-Pagan e White sui residui del Modulo 1, soglie nominali e calibrate |
| `us_c6_4b_variance_change.py` | `us_c6_4b_variance_change.csv` | Varianza nel tempo: Goldfeld-Quandt, ARCH-LM, varianza mobile, Brown-Forsythe |
| `us_c7_1_ob_synthetic.py` | `us_c7_1_ob_synthetic.csv` | Oaxaca-Blinder su dati sintetici con componenti note |
| `us_c7_2_covariates.py` | `us_c7_2_covariates.csv` | δ per partita, covariate candidate e specificazione del Modulo 2 |
| `us_c7_3_module2.py` | `us_c7_3_module2.csv`, `us_c7_3_module2_ci.csv` | Modulo 2 su finestre scorrevoli e suoi intervalli |
| `us_c7_3b_known_scenarios.py` | `us_c7_3b_known_scenarios.csv` | Decomposizione negli scenari noti: transizioni, sospensione 2019-20, fine stagione |
| `us_c7_4_did_support.py` | `us_c7_4_did_support.csv` | DiD delle neopromosse, Ñopo e supporto comune |
| `us_c8_3a_block_length.py` | `us_c8_3a_block_length.csv` | Lunghezza dei blocchi di Politis-White e copertura degli intervalli |
| `us_c8_3_validation.py` | `us_c8_3_validation_summary.csv` | Esecuzione di A e B_0.25 sulle 19 stagioni di validazione |
| `us_c10_scheme_validation.py` | `us_c10_scheme_thresholds.csv`, `us_c10_scheme_validation_summary.csv` | Lo schema del relatore (C3, C3_stop, C3_and) sulle 19 stagioni di validazione |
| `us_c11_worker_rules.py` | `us_c11_worker_rules_summary.csv` | Il lavoratore sceglie l'esito (R1, R2, R3), da solo, con freno fisso e con lo schema |
| `us_c12_anova_power.py` | `us_c12_anova_power.csv` | Verifica dell'allarme ANOVA dello schema: frequenza sui dati reali e potenza con cambiamenti inseriti |
| `us_c13_scheme_reference.py` | `us_c13_scheme_reference_thresholds.csv`, `us_c13_scheme_reference_summary.csv` | Lo schema con riferimento fisso (C3_ref, C3_ref_stop): allarme e diagnosi contro la stagione di calibrazione |
| `us_c15_oaxaca_position.py` | `us_c15_oaxaca_position.csv` | Robustezza di Oaxaca-Blinder nello schema: con e senza la covariata «position» |
| `us_c16_oaxaca_expected.py` | `us_c16_oaxaca_expected.csv` | Oaxaca-Blinder dello schema sull'errore atteso E_q[δ] invece che su δ realizzato |
| `us_c17_r3_reference.py` | `us_c17_r3_reference_summary.csv` | Il lavoratore R3 (esito più probabile) con lo schema a riferimento fisso |
| `us_c18_elo_refit.py` | `us_c18_elo_refit_params.csv`, `us_c18_elo_refit_aging.csv`, `us_c18_elo_refit_thresholds.csv`, `us_c18_elo_refit_summary.csv` | Ri-parametrizzazione annuale dell'Elo: invecchiamento del modello e schema a riferimento fisso sul modello ricalibrato |
| `us_c20_training_fits.py` | `us_c20_training_fits_errors.csv`, `us_c20_training_fits_summary.csv` | Verifiche sulle stagioni di training: il 2021-23 senza il Covid nel fit, e un fit aggiuntivo 2015-16 con lo schema a riferimento fisso (va eseguito prima di us_c19) |
| `us_c19_real_seasons.py` | `us_c19_real_seasons.csv` | Prime versioni dello schema: gli agenti sulle 19 stagioni vere di validazione, con i confronti appaiati stagione per stagione (dalle sintesi già versionate) |
| `us_c23_timing_placebo.py` | `us_c23_timing_placebo.csv`, `us_c23_timing_placebo_seasons.csv` | Controllo placebo sullo schema: capitale e segnale contro calendari di pari esposizione (permutati, ruotati, di un'altra stagione) e contro una frazione costante, sulle 19 stagioni vere senza puntata minima |
| `us_c24_paired_inference.py` | `us_c24_paired_inference.csv` | Inferenza appaiata sulle 19 stagioni vere: test dei segni, Wilcoxon e intervallo bootstrap del rapporto dei capitali tipici (dalle sintesi già versionate; va eseguito dopo us_c19) |
| `us_c26_season_thresholds.py` | `us_c26_season_thresholds.csv`, `us_c26_season_thresholds_seasons.csv`, `us_c26_season_thresholds_summary.csv`, `us_c26_season_thresholds_placebo.csv` | Lo schema con riferimento fisso e soglie dell'allarme al livello α sull'intera stagione (invece che a ogni giornata), sulle 19 stagioni vere, con i confronti appaiati e il controllo placebo |
| `us_c27_two_fold_diagnosis.py` | `us_c27_two_fold_thresholds.csv`, `us_c27_two_fold_diagnosis.csv`, `us_c27_two_fold_components.csv`, `us_c27_two_fold_decomposition.csv`, `us_c27_two_fold_seasons.csv`, `us_c27_two_fold_summary.csv`, `us_c27_two_fold_placebo.csv` | Diagnosi di Blinder-Oaxaca a due termini con i coefficienti del riferimento, sulla grandezza che ha fatto scattare l'allarme (media o dispersione di δ): confronto con la diagnosi a tre termini, scomposizione per stagione con intervalli, e lo schema con la nuova diagnosi sulle 19 stagioni vere |
| `us_c28_model_age.py` | `us_c28_model_age_seasons.csv`, `us_c28_model_age_tests.csv`, `us_c28_reference_setups.csv`, `us_c28_reference_seasons.csv`, `us_c28_reference_summary.csv` | Età del modello o tempo di calendario: modello congelato e modello ricalibrato ogni anno sulle stesse partite; e sensibilità dello schema alla stagione di riferimento (stagione di calibrazione o prima stagione successiva) |
| `us_c29_main_rules.py` | `us_c29_main_rules_seasons.csv`, `us_c29_main_rules_summary.csv` | La versione `M` (ferma fino a fine stagione dopo un errore strutturale) con le tre regole di scelta dell'esito, sulle 19 stagioni vere, confrontata con il quarto di Kelly della stessa regola |
| `us_c30_main_kellybench.py` | `us_c30_main_kellybench_summary.csv` | Le versioni `M`, sue varianti e la versione definitiva `F` sulla stagione 2023-24 (stagione vera e 500 ricostruite, seed di us_c14), esplorativo |
| `us_c31_main_population.py` | `us_c31_main_population_mu.csv`, `us_c31_main_population_summary.csv`, `us_c31_main_population_shares.csv` | La popolazione di strategie di us_c21 con la versione definitiva e la sua variante fino a fine stagione al posto delle versioni iniziali; figura con `us_c31_main_population_figure.py` |
| `us_c32_main_evolution.py` | `us_c32_main_evolution_genomes.csv`, `us_c32_main_evolution_seasons.csv` | L'evoluzione di us_c22 con due geni in più, soglie dell'allarme e diagnosi, che permettono di ritrovare la versione definitiva; figura con `us_c32_main_evolution_figure.py` |
| `us_c25_edge_simulation.py` | `us_c25_edge_simulation.csv` | Lo schema con riferimento fisso in un mondo simulato con vantaggio noto: esiti simulati sulle stagioni vere, con un vantaggio che resta, svanisce o si rovescia a metà stagione, il controllo senza vantaggio e un cambio di sola composizione delle partite; tutte le versioni dello schema (soglie per giornata e per stagione, diagnosi a tre e a due termini) |
| `us_c35_final_version.py` | `us_c35_final_version_seasons.csv`, `us_c35_final_version_summary.csv`, `us_c35_final_version_placebo.csv` | La versione definitiva `F` sulle 19 stagioni vere, con `M`, la riduzione fino a fine stagione e altri livelli dopo l'errore strutturale, i confronti appaiati e i controlli a pari esposizione |
| `us_c36_final_simulation.py` | `us_c36_final_simulation.csv` | La versione definitiva nel mondo simulato di us_c25 (stessi seed), con la frazione fissa di pari esposizione |
| `us_c33_main_alarm_trace.py` | `us_c33_main_alarm_trace.csv`, `us_c33_main_alarm_seasons.csv` | La versione definitiva giornata per giornata: statistiche dell'allarme e soglie, parti non spiegate, diagnosi, λ, capitale, scarto tipico dei residui; figure con `tesi_allarmi_figures.py` |
| `us_c34_alarm_matches.py` | `us_c34_alarm_windows.csv`, `us_c34_clear_favourites.csv`, `us_c34_alarm_summary.csv` | Le 40 partite dietro la prima diagnosi strutturale di ogni stagione e le favorite nette, per calibrazione e campo della favorita |
| `us_c37_season_diary.py` | `us_c37_season_diary.csv` | Il diario della versione definitiva scommessa per scommessa nel 2018-19, 2011-12 e 2013-14 |
| `us_c38_worker_correction.py` | `us_c38_worker_correction_seasons.csv`, `us_c38_worker_correction_summary.csv` | Un lavoratore che corregge le proprie previsioni imparando dagli errori passati, con il quarto di Kelly (esplorativo) |
| `us_c8_5_test_run.py` | `us_c8_5_test_run.csv` | Esecuzione unica sul test set 2023-24: ĝ, Oaxaca-Blinder, A e B_0.25 |
| `kellybench_2023_24.py` | `kellybench_2023_24.csv` | Stagione 2023-24 giocata come in KellyBench, partendo da £100 000, con lo schema e la sua variante con riferimento fisso eseguiti una volta |
| `us_c14_test_scheme_seeds.py` | `us_c14_test_scheme_seeds_summary.csv` | Lo schema sul 2023-24 su 500 stagioni ricostruite, appaiate con l'esecuzione unica (esplorativo) |
| `us_c9_1_dixon_coles.py` | `us_c9_1_dixon_coles.csv` | Dixon-Coles walk-forward: calibrazione e confronto con l'Elo |

Note:
- Con `--module1 dixon_coles` gli script di Oaxaca-Blinder e delle esecuzioni scrivono gli stessi risultati con il suffisso `_dc` (per esempio `us_c8_3_validation_summary_dc.csv`).
- Le uscite per seed delle esecuzioni lunghe sono in `results/raw/` (`.npz`, non versionate).
- I prefissi `us_c…` dei nomi sono identificativi storici delle analisi. Restano invariati perché i file congelati di `config/`, committati prima dello sblocco del test, citano i risultati con questi nomi.
- `build_thesis_tables.py` e `build_thesis_figures.py` producono il materiale per la tesi (vedi sotto), `verify_raw_data.py` verifica i CSV grezzi, `reproduce_all.py` riesegue e confronta tutto.

## Tabelle, figure e numeri per la tesi

```bash
.venv/Scripts/python.exe scripts/build_thesis_tables.py                       # tutte le tabelle e thesis/numeri.md
.venv/Scripts/python.exe scripts/build_thesis_tables.py --only tab_allarmi    # una sola tabella
.venv/Scripts/python.exe scripts/build_thesis_figures.py                      # tutte le figure PDF
```

I due script leggono solo i CSV elencati in `results/MANIFEST.sha256` e non calcolano nulla di nuovo.
- **Tabelle.** `thesis/tables/<nome>.tex` è LaTeX con booktabs (etichette in italiano, virgola decimale, fonte e SHA256 in nota). `thesis/tables/<nome>.csv` è la stessa tabella a piena precisione.
- **Figure.** `thesis/figures/tesi_<tema>.pdf` sono vettoriali e hanno uno stile comune. I PNG degli script degli esperimenti restano.
- **Numeri citabili.** `thesis/numeri.md` ha una voce per riga: valore, unità, CSV, selezione della riga, colonna e SHA256. `tests/test_thesis_outputs.py` rilegge ogni voce.

## La tesi

```bash
.venv/Scripts/python.exe scripts/build_tesi_latex.py --source thesis/TESI_kellybench.md   # tesi finale
.venv/Scripts/python.exe scripts/build_tesi_docx.py                                        # la stessa in Word
.venv/Scripts/python.exe scripts/build_tesi_latex.py                                      # versione precedente, thesis/TESI.md
```

Lo script converte il Markdown in `thesis/latex/<nome>_unibo.tex`, con il frontespizio di `thesis/latex/frontespizio_kellybench.tex` per la tesi finale (`thesis/latex/frontespizio.tex` per `TESI.md`), e lo compila con [Tectonic](https://tectonic-typesetting.github.io/) in `thesis/latex/<nome>_unibo.pdf` (`--tectonic PATH` se Tectonic non è nel PATH, `--tex-only` per scrivere solo il `.tex`). Per la tesi finale copia il PDF anche in `thesis/malservigi_federico_tesi.pdf`, il file consegnato. Se c'è, `thesis/latex/ringraziamenti.tex` viene aggiunto in fondo: è un file personale, non versionato, quindi senza di esso il PDF ricostruito non ha i ringraziamenti e non coincide byte per byte con quello consegnato.

## La tesi finale: KellyBench

Gli script della tesi finale sono nel gruppo `elo` di `scripts/reproduce_all.py`, tutti fra i passi lenti. Ogni stagione si gioca calibrando solo sulle precedenti, con l'Elo senza regola per le neopromosse (gli script impostano da sé `SHK_ELO_ENTRY=plain`). I file grezzi per stagione di `us_c45`, `us_c46` e `us_c47` vanno in `results/raw/`, che non è versionata.

| Script | Che cosa fa | Capitolo |
|---|---|---|
| `us_c41_calibration.py` | Calibrazione senza il 2023-24: modello Elo-Davidson sulle stagioni 2000-01 → 2022-23, riferimento del supervisore, soglie e diagnosi | 4 |
| `us_c41_test.py` | Il test sul 2023-24, la stagione di KellyBench, eseguito una volta, con il freno casuale e le stagioni ricostruite | 4 |
| `us_c42_rolling.py` | Lo stesso test ripetuto su ogni stagione dal 2003-04 al 2023-24, calibrando sulle precedenti | 5 |
| `us_c45_reparam.py` | «Riduce e riparametrizza»: dopo un errore strutturale il modello si ristima (esplorativo) | 5 |
| `us_c44_traces.py` | Le 21 stagioni giornata per giornata (allarme, diagnosi, capitale) | 5 |
| `us_c46_strong_refit.py` | I tre agenti della tesi: Kelly pieno, ristima a pesi uguali, ristima recente (λ = 1 sempre) | 5 |
| `us_c47_random_refit.py` | Le ristime del supervisore contro ristime fatte in giorni scelti a caso | 5 |
| `us_c48_synthetic_diagnosis.py` | La diagnosi su scenari sintetici in cui la risposta giusta è nota | 5 |
| `us_c49_season_end_fit.py` | I parametri stimati a stagione finita, per controllare la direzione delle ristime | 5 |
| `us_c50_diagnosis_value.py` | A che cosa serve distinguere un errore strutturale da un errore nei dati | 5 |
| `us_c43_population.py` | La popolazione delle tre strategie con la dinamica del replicatore | 6 |
| `us_c51_chapter2_checks.py` | Verifiche del capitolo 2: margine tolto con cinque metodi, intervallo di ĝ, falsi allarmi dell'ANOVA | 2 |
| `us_c40_past_reference.py` | Riferimento e fit scelti guardando il passato, sulla versione precedente (esplorativo) | — |

Figure: `scripts/tesi_kellybench_figures.py` (stagioni, 2016-17, 2020-21, popolazione) e `scripts/tesi_kellybench_schema_figure.py` (lo schema), in `thesis/figures/tesi_kb_*.png`.

## Stagione 2023-24 come in KellyBench

```bash
.venv/Scripts/python.exe scripts/kellybench_2023_24.py
```

A, B_0.25 e lo schema del relatore, con il Modulo 1 Elo e i parametri congelati, giocano gli esiti veri del 2023-24 data per data partendo da £100 000, senza floor e con floor di £0.01 e £1. Lo script scrive `results/kellybench_2023_24.csv`, con il bankroll in sterline per agente e per data, e `thesis/figures/kellybench_2023_24.png`. È un'esecuzione descrittiva: non cambia nessun parametro. Lo schema è stato costruito dopo l'esecuzione unica sul test, quindi le sue righe sono un risultato esplorativo, eseguito una sola volta.

## Protocollo di split, congelamento e sblocco

Lo split temporale è in `config/split.toml`:
- training: 2000-01, 2010-11, 2020-21;
- validazione: 19 stagioni;
- test: 2023-24.

Lo split è congelato il 2026-09-29 (commit `90a77a1`). Il codice legge le stagioni per ruolo con `shk.data.split.load_by_role`, che rifiuta il test finché `test_unlocked = false`.

1. I parametri liberi si calibrano sul solo training e si congelano in `config/frozen_params.toml`, scritto una volta dalla calibrazione sul training e committato il 2026-10-11 (su `main` con `eb421ca`). Il loader `shk.model.frozen_params.load_frozen_params` controlla che le chiavi siano esattamente quelle attese.
2. Il test set è sbloccato con `test_unlocked = true` il 2026-10-12 (su `main` con `eb421ca`), dopo il congelamento. Il 2023-24 è stato eseguito una sola volta, senza ritocchi.
3. Con Dixon-Coles come Modulo 1 la stessa procedura produce `config/frozen_params_dc.toml`, con la chiave in più `module1 = "dixon_coles"`. È committato il 2026-10-17 (su `main` con `eb421ca`), prima dell'esecuzione con Dixon-Coles.


## Limiti noti

- **Determinismo fra piattaforme.** I risultati sono deterministici a parità di seed, ma i confronti a 1e-12 e gli SHA256 presuppongono le stesse versioni di numpy, scipy e pandas (`results/environment.txt`). Su altre versioni o piattaforme una differenza va riportata, non nascosta.
- **Un CSV normalizzato** nel manifesto (vedi sopra).
- **Test set.** Le esecuzioni sul 2023-24 non sono rieseguite da reproduce_all.
- **Dati grezzi.** I CSV di football-data.co.uk possono cambiare nel tempo: il manifesto lo rileva.
- **Figure.** Le figure PNG non sono nel manifesto.
- **Un test slow noto rosso.** `tests/test_us_c2_acceptance.py::test_acceptance_centered_calibrated_phi_zero_within_mc_interval`
  fallisce per L = 40, un risultato noto: la calibrazione centrata funziona per L = 7 e 20. La versione non centrata
  (`test_acceptance_calibrated_phi_zero_within_mc_interval`) è marcata xfail.
