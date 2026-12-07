# Breakout Boards

Small open-source breakout boards I design in KiCad, mostly for fun and to learn. Each board lives in its own folder under [`boards/`](boards) with its KiCad project, docs, and a README that says plainly whether it has actually been built and tested.

## Boards

| Board | Main chip | What it's for | Status |
|---|---|---|---|
| [LDC2112 Inductive Touch](boards/LDC2112_Breakout) | TI LDC2112 | Touch buttons through metal: 2 channels, I2C, 3.3/5 V host, snap-off PCB coils | Designed, DRC clean, **not built yet** |

**Status levels:** *Designed* (files only, never built) → *Built* (works, with notes) → *Verified* (tested against its spec) → *Retired*.

## Layout of this repo

```
boards/
  <Board_Name>/
    <Board_Name>.kicad_pro / .kicad_sch / .kicad_pcb
    fp-lib-table + <lib>.pretty/   custom footprints, kept inside the board folder
    docs/                          renders, BOM, DRC report, notes
    README.md                      what it is, pinout, status, how to make it
    CHANGES.md                     revision history
_template/
  README.md                        starting point for a new board
```

Every board folder opens on its own in KiCad, with no global libraries to install.

## Adding a new board

1. Make a folder `boards/<Chip>_Breakout/` and save the KiCad project there.
2. Put any custom symbols or footprints in a project library inside that folder.
3. Copy [`_template/README.md`](_template/README.md) into it and fill it in.
4. Add a row to the table above.

## Opening the designs

Use KiCad 10 or newer and open the `.kicad_pro` file. Press **B** to refill zones before running DRC or plotting.

## License

Hardware designs are licensed under the **CERN Open Hardware Licence v2, Permissive** ([LICENSE](LICENSE)). You can use, modify, make and sell them; just keep the copyright and license notices. Provided as-is, with no warranty.

## A note on AI

The designs here are my own. Some have been reviewed or cleaned up with help from an AI assistant; each board's README says whether and how.
