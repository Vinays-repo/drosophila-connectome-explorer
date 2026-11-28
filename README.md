# Drosophila Whole-Brain Connectome Neural Processor

An interactive computational neuroscience simulator modeled on the **FlyWire *Drosophila melanogaster* Adult Whole-Brain Connectome** (139,255 proofread neurons, 50.2M+ chemical synapses, 8,453 cell types; Dorkenwald & Schlegel, *Nature*).

## Simulated Functional Circuits

1. **Optic & Antennal Sensory Lobes (~77,500 neurons, Acetylcholine)**: High-bandwidth sensory feature encoding.
2. **Mushroom Body (~4,400 Kenyon Cells + DANs, Dopamine + Acetylcholine)**: Sparse associative coding and novel pattern recombination.
3. **Lateral Horn (~3,800 neurons, GABA)**: Inhibitory salience gating and noise/hallucination suppression.
4. **Central Complex (~3,200 neurons, Glutamate + Serotonin)**: Executive routing, ring-attractor heading integration, and decision arbitration.
5. **Descending Neurons (~1,300 motor pathways, Acetylcholine)**: Actionable motor and execution command dispatch.

## Features

- Real-time **Leaky Integrate-and-Fire (LIF)** spiking neuron membrane potential trace (`mV`) and firing rate (`Hz`) telemetry.
- Interactive **Neurotransmitter Neuromodulation** sliders (Acetylcholine, Dopamine, GABA Inhibition, Glutamate, Serotonin).
- Animated synaptic spike propagation across the 5-region connectome topology canvas.
- Sensory stimulus pulse injection, connectome telemetry logging, and JSON state export.

## License

MIT License. Copyright (c) 2026 Vinay Kavalipurapu.
