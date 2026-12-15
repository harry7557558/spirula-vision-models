# Spirula Vision Models

This repository hosts machine learning models used by [Spirula Studio](https://github.com/harry7557558/spirula-studio).

## Models

See [Releases](https://github.com/harry7557558/spirula-vision-models/releases/) for publicly released models.

Parser for `.sswp` model weight format can be found under `src/nn/io/WeightPack.*`, and inference code can be found under `src/ssnet`, in Spirula Studio repository.

## Credit

Unless otherwise specified, model weights are released under Apache 2.0 license.

Part of weights are initialized from [LingBot-Vision](https://github.com/Robbyant/lingbot-vision) backbone. The rest are randomly initialized and trained from scratch.

All training data comes from a procedural scene generation and rendering engine I developed for another project. I received permission to release trained models under a more permissive license.

Some real-world data from [DIODE](https://diode-dataset.org/) are used for validation and testing.

## Funding

So far I've been training these models at my own cost. If you find my work helpful, consider donating through [GitHub Sponsors](https://github.com/sponsors/harry7557558).
