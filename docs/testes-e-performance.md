# Testes, regressão visual e profiling

> Detalhes movidos do README principal (texto original preservado, em inglês). Para a visão geral do projeto, veja o [README](../README.md).

## E2E test count history

See [GAMEPLAY_AUDIT.md](../GAMEPLAY_AUDIT.md) for the Phase 4 requirement table, corrections and deterministic combat coverage. The suite preserves the previous 26 executions and adds 22 gameplay executions across desktop/mobile Chromium.

Phase 5 preserves those 48 executions and adds 6 configuration executions (three scenarios in both profiles), for 54 total. Run them with `npm run test:e2e`; configuration-only coverage is `npm run test:e2e -- tests/config.spec.ts`.

## Visual regression

Phase 6 adds four screenshot tests, for **58 total executions**: desktop Home, desktop arena, mobile arena and desktop result. The four reviewed PNG baselines live in `tests/visual-baselines/`; temporary comparisons and traces remain ignored in `test-results/`.

```bash
npm run test:e2e -- tests/visual                    # compare against baselines
npm run test:e2e -- tests/visual --update-snapshots # regenerate after intentional visual changes
```

Review changed PNGs before accepting them. Baselines use desktop Chromium at 1280×900 and mobile Chromium at 393×852, with screenshots in CSS pixels. Home captures the full page. The existing development-only gameplay clock freezes rendering between updates and advances the real simulation to 5.02 seconds for both arenas. Result uses the real timer-end path and waits for successful MSW registration. Tests fix dates, isolate stored preferences, use normal local network fixtures, await assets/fonts, remove hover/focus, and disable screenshot animations. Deterministic spawns need no random seed.

Generate and compare with the same Playwright Chromium version, OS and available system fonts (the supplied baselines were generated on Windows). Font rasterization and WebGL can differ across operating systems; these snapshots do not replace real iPhone/Safari review.

## Production profiling

Run `npm run profile:game` separately from E2E and other heavy tasks. It builds the optimized app, serves `dist` locally on port 4188, and uses headless Playwright Chromium. Allow approximately four minutes: five real Play/play/Exit cycles followed by a real 180-second session. The external keyboard pilot uses actual controls and island collisions; it does not override gameplay, pause or accelerate time. Set `PROFILE_PORT` to change the preview port. Dependencies and the Playwright Chromium installation are required.

The command writes [performance/profile-results.json](../performance/profile-results.json) and regenerates [PERFORMANCE_REPORT.md](../PERFORMANCE_REPORT.md), then closes browser and preview. The report documents the machine, render submission FPS, P95 intervals, entity peaks and CDP page-heap measurements before/after forced GC. Raw timestamps and the five memory cycles are retained; traces, screenshots and temporary logs are not deliverables. Profiling scripts are never imported into production code or the normal E2E suite.

The recorded complete session averaged **26.05 FPS**, with **49 ms P95**, on software SwiftShader. Memory after GC increased across five cycles even though canvas/app cleanup and DOM/listener counts remained stable. This is evidence requiring further investigation, not proof of a leak or of performance on a physical GPU/iPhone. See the report for values and limitations.

## Known limitations (testing and performance)

- The test suite covers gameplay, interface, audio state, the requested deterministic network scenarios and four versioned visual states. Additional visual states remain follow-up work.
- Playwright traces are generated on failure; a committed HTML test report is not included.
- Network storage is a browser-local MSW implementation, not a remote backend. It requires localStorage for durable records and does not provide cross-device synchronization or transactional guarantees between concurrent tabs.
- Production profiling now has recorded three-minute evidence; the 60 FPS target was not achieved in this software-rendered environment. Physical-device performance and heap-retention diagnosis remain follow-up work.
- Real iPhone/Safari playback and hardware performance measurements need manual device validation; Chromium tests do not measure audible output.
