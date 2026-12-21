# Bandgap voltage reference

[Bandgap_7.asc](Bandgap_7.asc) is the LTspice schematic for the unloaded 3 V reference. A 1:8 NPN pair, a resistor network and a MOS feedback amplifier set the output. The data cover the bare core. All values are simulation results.

## Results

The reference runs used LTspice 24.1.10 for Windows, the Normal solver and `RELTOL=1e-5`.

| Test | Conditions | Result |
| --- | --- | --- |
| [Temperature](results/temperature/metrics.csv) | 3 V, 13 operating points from 0 to 100 °C | 1.219877 V at 27 °C, 1.659 mV peak to peak, 13.60 ppm/°C |
| [Line regulation](results/line-regulation/metrics.csv) | 2.70 to 3.30 V in 10 mV steps | 1.175, 1.165 and 1.212 mV/V at 0, 27 and 100 °C |
| [Supply rejection](results/psrr/metrics.csv) | 3 V DC, 1 V AC, 27 °C, 1 Hz to 1 MHz | 58.69 dB at 100 Hz |

Temperature coefficient uses the sampled voltage range divided by the 27 °C output and the 100 °C span. Line regulation uses the endpoint voltage change divided by 0.60 V. PSRR is `-20 log10(|Vref(ac)/VDD(ac)|)`.

**Solver sensitivity at 30 °C.** The [original sweep and repeat](results/default/vref-temperature-comparison.csv) both gave 1.218961 V at default tolerance. The tighter run gave 1.219872 V, matching the historical value. The absolute output-node current residual fell from about 678 nA to 0.014 nA. The table uses the tighter run throughout. See the logs for device geometry and ignored parameter warnings.

## Reproduce

1. Install LTspice with the standard symbols. Obtain an authorized copy of `tsmc180sim.txt` (T28M BSIM3, models `NMOS1` and `PMOS1`) and place it next to the schematic. The model card is excluded because redistribution rights are unconfirmed. The `QNPN` model is defined in the schematic and decks.
2. Check the card with `Get-FileHash .\tsmc180sim.txt -Algorithm SHA256`. The tested hash is `ec4ae4971bd9bcc276a612c792bca6b05c6527515f948b45413f588e3bc5fdca`.
3. Open the schematic and select Run to reproduce the default sweep. For the table, run the three decks below from the repository root in PowerShell with LTspice on PATH. The decks use relative model includes and omit unused machine-specific library paths.

```powershell
foreach ($deck in 'temperature.cir','line-regulation.cir','psrr.cir') {
    Start-Process -FilePath 'LTspice.exe' -ArgumentList '-b','-Run',$deck -Wait
}
```

Inspect `V(vref)` in each new RAW file. Compare against the CSV and RAW files under [results](results). The archived RAW titles and logs omit local paths. `Bandgap_7.cir` is the portable default-tolerance deck.
