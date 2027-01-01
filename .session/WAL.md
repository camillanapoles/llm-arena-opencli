# WAL.md — append-only (IGC v1.0, M1)

> Formato: `timestamp | evento | classe | causa | ação | resultado | sha_commit`
> Nunca se edita ou apaga entrada — correções são novas entradas.
> `sha_commit` = commit observado/causador da entrada (base verificada no momento).

2026-10-13T21:40:00Z | BOOT | IMPLEMENT | retomada do trabalho: usuário pediu ISSUE-2 "porém siga as instruções de continuidade (IGC v1.0)" | montar objeto .session/ e cumprir protocolo | objeto .session/ criado | 3d9b774
2026-10-13T21:41:00Z | RECON | FIX | M4: worktree local divergiu da linhagem (HEAD 3d9b774 × remoto 9acbc18 — reset do ambiente) | git fetch + reset --hard origin/arena/d917b13b-llm-arena-opencli + npm install | linhagem restaurada em 9acbc18, tree limpa | 9acbc18
2026-10-13T21:42:00Z | PLAN | IMPLEMENT | escopo IGC v1.0 + ISSUE-2 (issue #4): assinatura X-Hub-Signature-256, ping, docs/registro, equivalência repository_dispatch | INTENT.md + CONTEXT.md + STATE.yml | plano aprovado (critérios A1–A6) | 9acbc18
2026-10-13T22:05:00Z | EXEC | IMPLEMENT | ISSUE-2 (issue #4) sob IGC v1.0: webhook real conectado ao POST /api/events | src/gate/webhook.ts (HMAC-SHA256 X-Hub-Signature-256, timing-safe) + rawBody/401/ping no server + docs/WEBHOOK.md + scripts/registrar-webhook.sh + fix da fábrica (nunca emite issue sem entregavel) + ISSUE-009 curada | código pronto; débito da fábrica (gate 3 reprovado) quitado no mesmo fluxo | fd6ca27
2026-10-13T22:08:00Z | VERIFY | IMPLEMENT | critérios A1–A4 do INTENT | npm run ci (108/108) + make testes (236 verificações, EXIT 0) + bootstrap .session/bootstrap.sh (W2) verde | verificado — gate de teste satisfeito | fd6ca27
2026-10-13T22:10:00Z | GATE | CONTINUE | ciclo determinístico da cadeia indexada (acceptance: npm run ci) | node src/cli/pipeline-cli.ts cycle --id ISSUE-2 | SUCESSO COMPLETO → status delivered · nextIssue ISSUE-3 · direction continue · debts [] | fd6ca27
2026-10-13T22:12:00Z | EMIT | IMPLEMENT | E2: gate aprovado (verificação verde + WAL + CHECKPOINT) antes de emitir | commit fd6ca27 (trabalho) + commit de fechamento .session/ + push + comentários rotulados [IMPLEMENT] no PR #1 e na issue #3 (E3: rótulo + SHA + âncora WAL) | emissão preparada com cadeia auditável | fd6ca27
2026-10-13T22:25:00Z | EMIT | DEBT | comentário na issue #3 (deliverable ISSUE-009) rejeitado pelo GitHub: 403 Resource not accessible by integration (token do sandbox não escreve em issues) | conteúdo versionado em .session/emissoes/issue-3-comentario.md + DEBT D5 + comando pronto (gh issue comment 3 --body-file) | emitido como DEBT (M5); emissão do PR #1 concluída (issuecomment-6155983956) | fd6ca27
2026-10-13T23:10:00Z | RESUME | CONTINUE | worktree resetado entre turnos (divergência recorrente) — R2/M4 | git fetch + reset --hard origin (linhagem em 19afb06); cadeia CNJ avançou sozinha (ISSUE-009/010 COMPLETADAS pela fábrica) | linhagem restaurada; automação provou G1 | 19afb06
2026-10-13T23:12:00Z | AMENDA | IMPLEMENT | usuário emendou o contrato: IGC v1.0 → igc-continuity v2.1.0 (registry, WAL-no-CI, emit_guard, profile, capabilities, T1-T8) | contrato versionado em docs/IGC-v2.1.md; .igc-profile.yml (Art.10) + .igc-registry.yml (Art.7/A2'b) criados; ferramenta src/session/igc.ts + CLI | retificação em execução (profile nunca enfraquece axioma) | 19afb06
2026-10-13T23:13:00Z | SANITY | IMPLEMENT | M7/W1' (EV-1): sanidade de base vs upstream antes de seguir | diff amplo origin/main...HEAD = 82 arquivos/+10.111 -111 (coerente com duas pilhas; sem anomalia de revert) | base pinada 3d9b774911c2cda5ddbc39d2d8b88cd9de666182 gravada no profile | 19afb06
2026-10-13T23:14:00Z | EMIT | IMPLEMENT | E5 (EV-4) — contração causal do EMIT anterior (WAL#10) | efeito verificado: comentário [IMPLEMENT] publicado no PR #1 | resultado=https://github.com/camillanapoles/llm-arena-opencli/pull/1#issuecomment-6155983956 (débito D5 do issue #3 permanece aberto — 403) | fd6ca27
2026-10-13T22:27:08Z | M1 | FIX | WAL#12 citou WAL#10 como âncora do EMIT do PR; a entrada correta é WAL#7 (o #10 é o EMIT do webhook) | correção registrada como entrada nova (M1: nunca editar entradas) — ver DEBT.md M1 | âncora corrigida: EMIT PR = WAL#7 | 19afb06
2026-10-13T22:27:08Z | VERIFICAÇÃO | CONTINUE | retificação igc-continuity v2.1 implementada (motor+CLI+Art.8+T1-T8) | make testes 236/236 verde; npm run ci 118/118 verde (108 + 10 garantias IGC) | aceitação verde na linhagem | 19afb06
2026-10-13T22:27:08Z | GATE | CONTINUE | Art. 12: fechamento da retificação | close-gate 8/8 com round-trip T8 (clone frio offline verde) — nota 10.0 | pode fechar (Art. 12) | 19afb06
2026-10-13T22:29:34Z | EMIT | IMPLEMENT | retificação igc-continuity v2.1 entregue e verificada (118/118 + 236 + T8 offline) | emit event_id=push#igc-v2.1 rótulo=IMPLEMENT | PR #1 comment 6156582800 (https://github.com/camillanapoles/llm-arena-opencli/pull/1#issuecomment-6156582800) | 66a7fa9
2026-10-13T22:30:22Z | igc(ci) | CONTINUE | pipeline concluído (run_id=38477985120) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 38477985120) | 88e5acb
2026-10-13T22:30:28Z | igc(ci) | CONTINUE | pipeline concluído (run_id=38477990531) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 38477990531) | 33bb5a6
2026-10-13T22:35:00Z | FIX | FIX | M1 (refino): a âncora WAL#7 para o EMIT do PR (comment 6155983956) está correta; o parêntese de WAL#13 que chamava #10 de EMIT do webhook estava errado — #10 é AMENDA (retificação do contrato) | correção por entrada nova (M1) | âncoras finais: EMIT PR = WAL#7; contração E5 = WAL#12; EMIT v2.1 = WAL#16 | 66a7fa9
2026-10-13T22:36:11Z | igc(ci) | CONTINUE | pipeline concluído (run_id=38478751781) | C1: append WAL + recompute CHECKPOINT | pipeline CI verde (run 38478751781) | d7e51ca
2026-10-13T22:37:21Z | igc(ci) | CONTINUE | pipeline concluído (run_id=38478751765) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 38478751765) | 707c940
2026-10-13T22:37:26Z | igc(ci) | CONTINUE | pipeline concluído (run_id=38478747016) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 38478747016) | 49c0bcd
2026-10-14T00:00:49Z | igc(ci) | CONTINUE | pipeline concluído (run_id=38487543275) | C1: append WAL + recompute CHECKPOINT | pipeline CI verde (run 38487543275) | 041b6ec
2026-10-14T00:02:04Z | igc(ci) | CONTINUE | pipeline concluído (run_id=38487543356) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 38487543356) | 98cb72e
2026-10-14T00:12:40Z | igc(ci) | CONTINUE | pipeline concluído (run_id=38488726019) | C1: append WAL + recompute CHECKPOINT | pipeline CI verde (run 38488726019) | e5a5788
2026-10-14T00:13:48Z | igc(ci) | CONTINUE | pipeline concluído (run_id=38488725712) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 38488725712) | c8a8ac2
2026-10-14T00:46:55Z | igc(ci) | CONTINUE | pipeline concluído (run_id=38491985538) | C1: append WAL + recompute CHECKPOINT | pipeline CI verde (run 38491985538) | 536f76a
2026-10-14T00:47:01Z | igc(ci) | CONTINUE | pipeline concluído (run_id=38491990384) | C1: append WAL + recompute CHECKPOINT | pipeline CI verde (run 38491990384) | a0b00af
2026-10-14T00:48:06Z | igc(ci) | CONTINUE | pipeline concluído (run_id=38491990265) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 38491990265) | cfad563
2026-10-14T00:49:47Z | igc(ci) | CONTINUE | pipeline concluído (run_id=38492248793) | C1: append WAL + recompute CHECKPOINT | pipeline CI verde (run 38492248793) | d1b1d37
2026-10-14T00:51:03Z | igc(ci) | CONTINUE | pipeline concluído (run_id=38492248665) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 38492248665) | c973397
2026-10-14T16:09:13Z | igc(ci) | CONTINUE | pipeline concluído (run_id=38595251029) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 38595251029) | d5c9cef
2026-10-15T15:56:55Z | igc(ci) | CONTINUE | pipeline concluído (run_id=38764432905) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 38764432905) | 50dfefc
2026-10-16T15:45:19Z | igc(ci) | CONTINUE | pipeline concluído (run_id=38926168862) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 38926168862) | 1208de7
2026-10-19T17:56:15Z | igc(ci) | CONTINUE | pipeline concluído (run_id=39298031075) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 39298031075) | 4713cd0
2026-10-20T16:00:30Z | igc(ci) | CONTINUE | pipeline concluído (run_id=39453237230) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 39453237230) | a26c959
2026-10-21T16:17:24Z | igc(ci) | CONTINUE | pipeline concluído (run_id=39633058538) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 39633058538) | a793d9c
2026-10-22T16:15:52Z | igc(ci) | CONTINUE | pipeline concluído (run_id=39812152722) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 39812152722) | a36b061
2026-10-23T16:05:31Z | igc(ci) | CONTINUE | pipeline concluído (run_id=39983512305) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 39983512305) | c0886f4
2026-10-26T17:51:28Z | igc(ci) | CONTINUE | pipeline concluído (run_id=40372160060) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 40372160060) | 0e48867
2026-10-27T17:00:57Z | igc(ci) | CONTINUE | pipeline concluído (run_id=40546126970) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 40546126970) | 58f249e
2026-10-28T17:36:10Z | igc(ci) | CONTINUE | pipeline concluído (run_id=40736905848) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 40736905848) | 324c407
2026-10-29T17:46:48Z | igc(ci) | CONTINUE | pipeline concluído (run_id=40924189800) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 40924189800) | bace378
2026-10-30T17:26:03Z | igc(ci) | CONTINUE | pipeline concluído (run_id=41098436105) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 41098436105) | 63b5836
2026-11-02T21:01:24Z | igc(ci) | CONTINUE | pipeline concluído (run_id=41524091773) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 41524091773) | f2e007f
2026-11-03T18:48:07Z | igc(ci) | CONTINUE | pipeline concluído (run_id=41696809999) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 41696809999) | d4a6584
2026-11-04T19:01:44Z | igc(ci) | CONTINUE | pipeline concluído (run_id=41892527878) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 41892527878) | 9eadab9
2026-11-05T19:14:22Z | igc(ci) | CONTINUE | pipeline concluído (run_id=42091584749) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 42091584749) | 3e83040
2026-11-06T18:40:43Z | igc(ci) | CONTINUE | pipeline concluído (run_id=42272529974) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 42272529974) | ddd6093
2026-11-09T21:45:13Z | igc(ci) | CONTINUE | pipeline concluído (run_id=42705075560) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 42705075560) | adcf0b1
2026-11-10T19:02:16Z | igc(ci) | CONTINUE | pipeline concluído (run_id=42880796820) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 42880796820) | a02c506
2026-11-11T19:00:07Z | igc(ci) | CONTINUE | pipeline concluído (run_id=43082700060) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 43082700060) | 4270a0c
2026-11-12T19:19:10Z | igc(ci) | CONTINUE | pipeline concluído (run_id=43288489722) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 43288489722) | 57fc139
2026-11-13T18:55:53Z | igc(ci) | CONTINUE | pipeline concluído (run_id=43486961823) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 43486961823) | 59ab4b5
2026-11-16T21:25:23Z | igc(ci) | CONTINUE | pipeline concluído (run_id=43959498883) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 43959498883) | ecadbbc
2026-11-17T20:13:25Z | igc(ci) | CONTINUE | pipeline concluído (run_id=44166519922) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 44166519922) | f56440e
2026-11-18T19:45:13Z | igc(ci) | CONTINUE | pipeline concluído (run_id=44383090616) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 44383090616) | c48cc35
2026-11-19T19:45:15Z | igc(ci) | CONTINUE | pipeline concluído (run_id=44601087382) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 44601087382) | 6ea539e
2026-11-20T19:25:07Z | igc(ci) | CONTINUE | pipeline concluído (run_id=44801499841) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 44801499841) | 3a84cf2
2026-11-23T23:02:39Z | igc(ci) | CONTINUE | pipeline concluído (run_id=45284872235) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 45284872235) | a35ed45
2026-11-24T21:42:27Z | igc(ci) | CONTINUE | pipeline concluído (run_id=45493375729) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 45493375729) | 4500bea
2026-11-25T20:50:41Z | igc(ci) | CONTINUE | pipeline concluído (run_id=45698389939) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 45698389939) | 6249c47
2026-11-26T20:42:10Z | igc(ci) | CONTINUE | pipeline concluído (run_id=45892658616) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 45892658616) | dc07773
2026-11-27T20:28:44Z | igc(ci) | CONTINUE | pipeline concluído (run_id=46063627563) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 46063627563) | 1b60890
2026-12-01T00:37:00Z | igc(ci) | CONTINUE | pipeline concluído (run_id=46546303886) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 46546303886) | c4ce12a
2026-12-02T09:43:17Z | igc(ci) | CONTINUE | pipeline concluído (run_id=46853448126) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 46853448126) | bb47b1f
2026-12-03T14:05:08Z | igc(ci) | CONTINUE | pipeline concluído (run_id=47122204295) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 47122204295) | bbec01a
2026-12-04T20:04:13Z | igc(ci) | CONTINUE | pipeline concluído (run_id=47414306604) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 47414306604) | ea64f88
2026-12-08T00:58:08Z | igc(ci) | CONTINUE | pipeline concluído (run_id=47958119330) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 47958119330) | 6ecac5f
2026-12-08T22:46:36Z | igc(ci) | CONTINUE | pipeline concluído (run_id=48179496827) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 48179496827) | 7d9a903
2026-12-10T01:56:40Z | igc(ci) | CONTINUE | pipeline concluído (run_id=48452196723) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 48452196723) | 3e6aab8
2026-12-11T04:59:25Z | igc(ci) | CONTINUE | pipeline concluído (run_id=48717023843) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 48717023843) | 7662362
2026-12-12T04:45:33Z | igc(ci) | CONTINUE | pipeline concluído (run_id=48932248992) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 48932248992) | 15b0190
2026-12-15T09:06:34Z | igc(ci) | CONTINUE | pipeline concluído (run_id=49503682309) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 49503682309) | 77d06b6
2026-12-16T05:23:52Z | igc(ci) | CONTINUE | pipeline concluído (run_id=49725741278) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 49725741278) | 6d9b27f
2026-12-16T20:34:23Z | igc(ci) | CONTINUE | pipeline concluído (run_id=49897981360) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 49897981360) | f2d7e70
2026-12-17T17:27:42Z | igc(ci) | CONTINUE | pipeline concluído (run_id=50113356682) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 50113356682) | 958074d
2026-12-18T17:04:46Z | igc(ci) | CONTINUE | pipeline concluído (run_id=50344581811) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 50344581811) | 3751019
2026-12-21T20:35:01Z | igc(ci) | CONTINUE | pipeline concluído (run_id=50892559967) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 50892559967) | a0addb3
2026-12-22T18:29:56Z | igc(ci) | CONTINUE | pipeline concluído (run_id=51135997548) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 51135997548) | ed57997
2026-12-23T18:24:42Z | igc(ci) | CONTINUE | pipeline concluído (run_id=51405598802) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 51405598802) | 44ca814
2026-12-24T18:04:20Z | igc(ci) | CONTINUE | pipeline concluído (run_id=51639639144) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 51639639144) | af0bc07
2026-12-25T18:03:55Z | igc(ci) | CONTINUE | pipeline concluído (run_id=51825914422) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 51825914422) | 6fafc16
2026-12-28T21:49:24Z | igc(ci) | CONTINUE | pipeline concluído (run_id=52392382077) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 52392382077) | fceb592
2026-12-29T19:23:23Z | igc(ci) | CONTINUE | pipeline concluído (run_id=52595130226) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 52595130226) | a56790a
2026-12-30T18:52:44Z | igc(ci) | CONTINUE | pipeline concluído (run_id=52816918153) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 52816918153) | f08ee2b
2026-12-31T19:14:54Z | igc(ci) | CONTINUE | pipeline concluído (run_id=53023203623) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 53023203623) | 27cdbf3
2027-01-01T19:14:08Z | igc(ci) | CONTINUE | pipeline concluído (run_id=53185887090) | C1: append WAL + recompute CHECKPOINT | pipeline gates verde (run 53185887090) | bb0651c
